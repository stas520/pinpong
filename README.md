import sys
import random
import sqlite3
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QVBoxLayout,
                             QHBoxLayout, QLabel, QLineEdit, QPushButton,
                             QMessageBox, QStackedWidget, QComboBox, QGridLayout,
                             QTableWidget, QTableWidgetItem, QTabWidget)
from PyQt5.QtCore import QTimer, Qt, pyqtSignal
from PyQt5.QtGui import QFont, QPainter, QColor, QBrush


class Database:
    def __init__(self, db_name="pong_game.db"):
        self.db_name = db_name
        self.init_database()

    def init_database(self):
        conn = sqlite3.connect(self.db_name)
        cursor = conn.cursor()
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS players (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                username TEXT UNIQUE NOT NULL,
                registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS games (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                player1_name TEXT NOT NULL,
                player2_name TEXT NOT NULL,
                player1_score INTEGER NOT NULL,
                player2_score INTEGER NOT NULL,
                max_score INTEGER NOT NULL,
                winner_name TEXT NOT NULL,
                game_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS player_stats (
                player_id INTEGER PRIMARY KEY,
                username TEXT UNIQUE NOT NULL,
                games_played INTEGER DEFAULT 0,
                games_won INTEGER DEFAULT 0,
                total_goals_scored INTEGER DEFAULT 0
            )
        ''')
        
        conn.commit()
        conn.close()

    def add_player(self, username):
        conn = sqlite3.connect(self.db_name)
        cursor = conn.cursor()
        try:
            cursor.execute("INSERT INTO players (username) VALUES (?)", (username,))
            player_id = cursor.lastrowid
            cursor.execute("INSERT INTO player_stats (player_id, username) VALUES (?, ?)", 
                         (player_id, username))
            conn.commit()
            return True
        except sqlite3.IntegrityError:
            return False
        finally:
            conn.close()

    def get_player_id(self, username):
        conn = sqlite3.connect(self.db_name)
        cursor = conn.cursor()
        cursor.execute("SELECT id FROM players WHERE username = ?", (username,))
        result = cursor.fetchone()
        conn.close()
        return result[0] if result else None

    def save_game_result(self, player1_name, player2_name, player1_score,
                        player2_score, max_score, winner_name):
        conn = sqlite3.connect(self.db_name)
        cursor = conn.cursor()
        
        cursor.execute('''
            INSERT INTO games (player1_name, player2_name, player1_score, 
                             player2_score, max_score, winner_name)
            VALUES (?, ?, ?, ?, ?, ?)
        ''', (player1_name, player2_name, player1_score, player2_score, 
              max_score, winner_name))
        
        player1_id = self.get_player_id(player1_name)
        player2_id = self.get_player_id(player2_name)
        
        for player_id, score, is_winner in [
            (player1_id, player1_score, winner_name == player1_name),
            (player2_id, player2_score, winner_name == player2_name)
        ]:
            if player_id:
                cursor.execute('''
                    UPDATE player_stats 
                    SET games_played = games_played + 1,
                        games_won = games_won + ?,
                        total_goals_scored = total_goals_scored + ?
                    WHERE player_id = ?
                ''', (1 if is_winner else 0, score, player_id))
        
        conn.commit()
        conn.close()

    def get_game_history(self, limit=10):
        conn = sqlite3.connect(self.db_name)
        cursor = conn.cursor()
        cursor.execute('''
            SELECT player1_name, player2_name, player1_score, player2_score,
                   max_score, winner_name, game_date
            FROM games ORDER BY game_date DESC LIMIT ?
        ''', (limit,))
        results = cursor.fetchall()
        conn.close()
        return results

    def get_player_stats(self):
        conn = sqlite3.connect(self.db_name)
        cursor = conn.cursor()
        cursor.execute('''
            SELECT username, games_played, games_won, total_goals_scored,
                   CASE WHEN games_played > 0 
                        THEN ROUND(games_won * 100.0 / games_played, 1)
                        ELSE 0 
                   END as win_percentage
            FROM player_stats 
            ORDER BY games_won DESC, win_percentage DESC
        ''')
        results = cursor.fetchall()
        conn.close()
        return results


class LoginWindow(QWidget):
    login_success = pyqtSignal(str)
    show_registration = pyqtSignal()

    def __init__(self, database):
        super().__init__()
        self.database = database
        self.init_ui()

    def init_ui(self):
        layout = QVBoxLayout()
        layout.setContentsMargins(30, 30, 30, 30)

        title = QLabel("Вход в игру Пинг-Понг")
        title.setFont(QFont("Arial", 16, QFont.Bold))
        title.setAlignment(Qt.AlignCenter)
        layout.addWidget(title)

        layout.addSpacing(20)
        layout.addWidget(QLabel("Имя игрока:"))
        self.username_input = QLineEdit()
        self.username_input.setMinimumHeight(35)
        layout.addWidget(self.username_input)

        layout.addSpacing(10)
        self.login_btn = QPushButton("Войти")
        self.login_btn.clicked.connect(self.login)
        layout.addWidget(self.login_btn)

        buttons_layout = QHBoxLayout()
        self.register_btn = QPushButton("Регистрация")
        self.register_btn.clicked.connect(self.show_registration)
        buttons_layout.addWidget(self.register_btn)

        self.stats_btn = QPushButton("Статистика")
        self.stats_btn.clicked.connect(self.show_statistics)
        buttons_layout.addWidget(self.stats_btn)

        layout.addLayout(buttons_layout)
        self.setLayout(layout)

    def login(self):
        username = self.username_input.text().strip()
        if not username:
            QMessageBox.warning(self, "Ошибка", "Введите имя игрока")
            return
        if self.database.get_player_id(username) is None:
            QMessageBox.warning(self, "Ошибка", "Игрок не найден")
            return
        self.login_success.emit(username)

    def show_statistics(self):
        self.stats_window = StatisticsWindow(self.database)
        self.stats_window.setFixedSize(600, 400)
        self.stats_window.show()


class RegistrationWindow(QWidget):
    registration_success = pyqtSignal(str)
    show_login = pyqtSignal()

    def __init__(self, database):
        super().__init__()
        self.database = database
        self.init_ui()

    def init_ui(self):
        layout = QVBoxLayout()
        layout.setContentsMargins(30, 30, 30, 30)

        title = QLabel("Регистрация")
        title.setFont(QFont("Arial", 16, QFont.Bold))
        title.setAlignment(Qt.AlignCenter)
        layout.addWidget(title)

        layout.addSpacing(20)
        layout.addWidget(QLabel("Имя игрока:"))
        self.username_input = QLineEdit()
        self.username_input.setMinimumHeight(35)
        layout.addWidget(self.username_input)

        layout.addSpacing(10)
        self.register_btn = QPushButton("Зарегистрироваться")
        self.register_btn.clicked.connect(self.register)
        layout.addWidget(self.register_btn)

        self.back_btn = QPushButton("Назад")
        self.back_btn.clicked.connect(self.show_login)
        layout.addWidget(self.back_btn)

        self.setLayout(layout)

    def register(self):
        username = self.username_input.text().strip()
        if not username:
            QMessageBox.warning(self, "Ошибка", "Введите имя игрока")
            return
        if self.database.add_player(username):
            QMessageBox.information(self, "Успех", "Регистрация завершена!")
            self.registration_success.emit(username)
        else:
            QMessageBox.warning(self, "Ошибка", "Игрок уже существует")


class StatisticsWindow(QWidget):
    def __init__(self, database):
        super().__init__()
        self.database = database
        self.init_ui()

    def init_ui(self):
        layout = QVBoxLayout()
        layout.setContentsMargins(20, 20, 20, 20)

        title = QLabel("Статистика")
        title.setFont(QFont("Arial", 16, QFont.Bold))
        title.setAlignment(Qt.AlignCenter)
        layout.addWidget(title)

        tabs = QTabWidget()

        history_tab = QWidget()
        history_layout = QVBoxLayout()
        self.history_table = QTableWidget()
        self.history_table.setColumnCount(5)
        self.history_table.setHorizontalHeaderLabels(["Игрок 1", "Игрок 2", "Счет", "Победитель", "Дата"])
        history_layout.addWidget(self.history_table)
        history_tab.setLayout(history_layout)

        stats_tab = QWidget()
        stats_layout = QVBoxLayout()
        self.stats_table = QTableWidget()
        self.stats_table.setColumnCount(5)
        self.stats_table.setHorizontalHeaderLabels(["Игрок", "Игр", "Побед", "Голов", "Побед %"])
        stats_layout.addWidget(self.stats_table)
        stats_tab.setLayout(stats_layout)

        tabs.addTab(history_tab, "История")
        tabs.addTab(stats_tab, "Статистика")
        layout.addWidget(tabs)

        refresh_btn = QPushButton("Обновить")
        refresh_btn.clicked.connect(self.load_data)
        layout.addWidget(refresh_btn)

        self.setLayout(layout)
        self.load_data()

    def load_data(self):
        games = self.database.get_game_history()
        self.history_table.setRowCount(len(games))
        for row, game in enumerate(games):
            player1, player2, score1, score2, max_score, winner, date = game
            self.history_table.setItem(row, 0, QTableWidgetItem(player1))
            self.history_table.setItem(row, 1, QTableWidgetItem(player2))
            self.history_table.setItem(row, 2, QTableWidgetItem(f"{score1}:{score2}"))
            self.history_table.setItem(row, 3, QTableWidgetItem(winner))
            self.history_table.setItem(row, 4, QTableWidgetItem(date.split('.')[0]))

        stats = self.database.get_player_stats()
        self.stats_table.setRowCount(len(stats))
        for row, stat in enumerate(stats):
            username, games_played, games_won, goals, win_percentage = stat
            self.stats_table.setItem(row, 0, QTableWidgetItem(username))
            self.stats_table.setItem(row, 1, QTableWidgetItem(str(games_played)))
            self.stats_table.setItem(row, 2, QTableWidgetItem(str(games_won)))
            self.stats_table.setItem(row, 3, QTableWidgetItem(str(goals)))
            self.stats_table.setItem(row, 4, QTableWidgetItem(str(win_percentage)))

        self.history_table.resizeColumnsToContents()
        self.stats_table.resizeColumnsToContents()


class GameSetupWindow(QWidget):
    game_setup_complete = pyqtSignal(str, str, int)

    def __init__(self, database):
        super().__init__()
        self.database = database
        self.init_ui()

    def init_ui(self):
        layout = QVBoxLayout()
        layout.setContentsMargins(30, 30, 30, 30)

        title = QLabel("Настройка игры")
        title.setFont(QFont("Arial", 16, QFont.Bold))
        title.setAlignment(Qt.AlignCenter)
        layout.addWidget(title)

        players_layout = QGridLayout()
        players_layout.addWidget(QLabel("Игрок 1:"), 0, 0)
        self.player1_input = QLineEdit()
        players_layout.addWidget(self.player1_input, 0, 1)
        players_layout.addWidget(QLabel("W/S"), 0, 2)

        players_layout.addWidget(QLabel("Игрок 2:"), 1, 0)
        self.player2_input = QLineEdit()
        players_layout.addWidget(self.player2_input, 1, 1)
        players_layout.addWidget(QLabel("↑/↓"), 1, 2)

        layout.addLayout(players_layout)
        layout.addWidget(QLabel("Играть до:"))
        
        self.score_combo = QComboBox()
        self.score_combo.addItems(["3", "5", "7", "10"])
        self.score_combo.setCurrentIndex(1)
        layout.addWidget(self.score_combo)

        buttons_layout = QHBoxLayout()
        self.start_btn = QPushButton("Начать игру")
        self.start_btn.clicked.connect(self.start_game)
        buttons_layout.addWidget(self.start_btn)

        self.back_btn = QPushButton("Назад")
        self.back_btn.clicked.connect(lambda: self.parent().setCurrentIndex(0))
        buttons_layout.addWidget(self.back_btn)

        layout.addLayout(buttons_layout)
        self.setLayout(layout)

    def start_game(self):
        player1 = self.player1_input.text().strip()
        player2 = self.player2_input.text().strip()
        
        if not player1 or not player2:
            QMessageBox.warning(self, "Ошибка", "Введите имена игроков")
            return
        if player1 == player2:
            QMessageBox.warning(self, "Ошибка", "Имена должны отличаться")
            return
            
        max_score = int(self.score_combo.currentText())
        self.game_setup_complete.emit(player1, player2, max_score)


class PongGame(QWidget):
    return_to_menu_requested = pyqtSignal()

    def __init__(self, player1, player2, max_score, database):
        super().__init__()
        self.player1, self.player2, self.max_score = player1, player2, max_score
        self.database = database
        self.game_active = self.game_finished = False
        self.timer = None
        self.left_up = self.left_down = self.right_up = self.right_down = False
        
        self.init_game()
        self.setFixedSize(800, 600)
        self.setWindowTitle(f"Пинг-Понг - {player1} vs {player2}")
        self.setFocusPolicy(Qt.StrongFocus)
        QTimer.singleShot(500, self.start_game)

    def init_game(self):
        # Размеры поля
        self.width = 800
        self.height = 600
        
        # Параметры мяча
        self.ball_x = self.width // 2
        self.ball_y = self.height // 2
        self.ball_size = 15
        self.ball_speed_x = 4
        self.ball_speed_y = 4
        self.ball_dx = random.choice([-1, 1])
        self.ball_dy = random.choice([-1, 1]) * 0.5
        
        # Параметры ракеток
        self.paddle_width = 15
        self.paddle_height = 100
        self.left_paddle_x = 20
        self.right_paddle_x = self.width - 35
        self.left_paddle_y = self.height // 2 - self.paddle_height // 2
        self.right_paddle_y = self.height // 2 - self.paddle_height // 2
        self.paddle_speed = 8
        
        # Счет
        self.left_score = 0
        self.right_score = 0

    def start_game(self):
        self.game_active = True
        if not self.timer:
            self.timer = QTimer()
            self.timer.timeout.connect(self.update_game)
            self.timer.start(1000 // 60)  # 60 FPS

    def stop_game(self):
        self.game_active = False
        if self.timer and self.timer.isActive():
            self.timer.stop()

    def paintEvent(self, event):
        painter = QPainter(self)
        painter.setRenderHint(QPainter.Antialiasing)
        
        # Фон
        painter.fillRect(0, 0, self.width, self.height, QColor(191, 255, 0))
        
        # Центральная линия
        painter.setPen(QColor(0, 100, 0))
        for i in range(0, self.height, 30):
            painter.drawRect(self.width // 2 - 1, i, 2, 15)

        # Мяч
        if self.game_active:
            painter.setBrush(QBrush(QColor(0, 0, 139)))
            painter.drawRect(int(self.ball_x), int(self.ball_y), self.ball_size, self.ball_size)

        # Ракетки
        painter.fillRect(self.left_paddle_x, int(self.left_paddle_y), 
                        self.paddle_width, self.paddle_height, QColor(139, 0, 0))
        painter.fillRect(self.right_paddle_x, int(self.right_paddle_y), 
                        self.paddle_width, self.paddle_height, QColor(139, 0, 0))

        # Счет
        painter.setFont(QFont("Arial", 30, QFont.Bold))
        painter.setPen(QColor(0, 0, 0))
        painter.drawText(self.width // 4 - 20, 60, str(self.left_score))
        painter.drawText(3 * self.width // 4 - 20, 60, str(self.right_score))

        # Имена игроков
        painter.setFont(QFont("Arial", 12))
        painter.drawText(10, 30, self.player1)
        painter.drawText(self.width - 120, 30, self.player2)

        # Управление
        painter.setFont(QFont("Arial", 10))
        painter.drawText(10, self.height - 20, "Управление: W/S")
        painter.drawText(self.width - 120, self.height - 20, "Управление: ↑/↓")

        # Цель игры
        painter.drawText(self.width // 2 - 50, 30, f"Игра до {self.max_score}")

        # Экран окончания игры
        if self.game_finished:
            painter.fillRect(0, 0, self.width, self.height, QColor(0, 0, 0, 180))
            painter.setFont(QFont("Arial", 36, QFont.Bold))
            painter.setPen(QColor(255, 255, 255))
            winner = self.player1 if self.left_score > self.right_score else self.player2
            winner_text = f"Победитель: {winner}!"
            text_width = painter.fontMetrics().width(winner_text)
            painter.drawText(self.width // 2 - text_width // 2, self.height // 2 - 50, winner_text)
            
            painter.setFont(QFont("Arial", 16))
            restart_text = "Нажмите R для реванша"
            text_width = painter.fontMetrics().width(restart_text)
            painter.drawText(self.width // 2 - text_width // 2, self.height // 2 + 20, restart_text)
            
            menu_text = "Нажмите M для возврата в меню"
            text_width = painter.fontMetrics().width(menu_text)
            painter.drawText(self.width // 2 - text_width // 2, self.height // 2 + 50, menu_text)

    def keyPressEvent(self, event):
        if self.game_finished:
            if event.key() == Qt.Key_R:
                self.restart_game()
            elif event.key() == Qt.Key_M:
                self.return_to_menu()
            return
            
        if not self.game_active:
            return

        if event.key() == Qt.Key_W:
            self.left_up = True
        elif event.key() == Qt.Key_S:
            self.left_down = True
        elif event.key() == Qt.Key_Up:
            self.right_up = True
        elif event.key() == Qt.Key_Down:
            self.right_down = True

    def keyReleaseEvent(self, event):
        if event.key() == Qt.Key_W:
            self.left_up = False
        elif event.key() == Qt.Key_S:
            self.left_down = False
        elif event.key() == Qt.Key_Up:
            self.right_up = False
        elif event.key() == Qt.Key_Down:
            self.right_down = False

    def update_game(self):
        if not self.game_active or self.game_finished:
            return

        # Движение левой ракетки (W/S)
        if self.left_up:
            self.left_paddle_y = max(0, self.left_paddle_y - self.paddle_speed)
        if self.left_down:
            self.left_paddle_y = min(self.height - self.paddle_height, 
                                   self.left_paddle_y + self.paddle_speed)

        # Движение правой ракетки (↑/↓)
        if self.right_up:
            self.right_paddle_y = max(0, self.right_paddle_y - self.paddle_speed)
        if self.right_down:
            self.right_paddle_y = min(self.height - self.paddle_height, 
                                    self.right_paddle_y + self.paddle_speed)

        # Движение мяча
        self.ball_x += self.ball_speed_x * self.ball_dx
        self.ball_y += self.ball_speed_y * self.ball_dy

        # Отскок от верхней и нижней стенок
        if self.ball_y <= 0 or self.ball_y >= self.height - self.ball_size:
            self.ball_dy *= -1

        # Столкновение с левой ракеткой
        if (self.ball_dx < 0 and 
            self.ball_x <= self.left_paddle_x + self.paddle_width and
            self.ball_x >= self.left_paddle_x and
            self.ball_y + self.ball_size >= self.left_paddle_y and
            self.ball_y <= self.left_paddle_y + self.paddle_height):
            
            self.ball_dx = 1  # Меняем направление
            # Угол отскока в зависимости от места удара
            hit_pos = (self.ball_y - self.left_paddle_y) / self.paddle_height
            self.ball_dy = (hit_pos - 0.5) * 2
            # Увеличиваем скорость
            self.ball_speed_x = min(8, self.ball_speed_x * 1.05)

        # Столкновение с правой ракеткой
        if (self.ball_dx > 0 and 
            self.ball_x + self.ball_size >= self.right_paddle_x and
            self.ball_x <= self.right_paddle_x + self.paddle_width and
            self.ball_y + self.ball_size >= self.right_paddle_y and
            self.ball_y <= self.right_paddle_y + self.paddle_height):
            
            self.ball_dx = -1  # Меняем направление
            # Угол отскока в зависимости от места удара
            hit_pos = (self.ball_y - self.right_paddle_y) / self.paddle_height
            self.ball_dy = (hit_pos - 0.5) * 2
            # Увеличиваем скорость
            self.ball_speed_x = min(8, self.ball_speed_x * 1.05)

        # Гол в левые ворота
        if self.ball_x < 0:
            self.right_score += 1
            self.reset_ball()

        # Гол в правые ворота
        if self.ball_x > self.width:
            self.left_score += 1
            self.reset_ball()

        # Проверка окончания игры
        if self.left_score >= self.max_score or self.right_score >= self.max_score:
            self.game_finished = True
            self.game_active = False
            winner = self.player1 if self.left_score > self.right_score else self.player2
            self.database.save_game_result(self.player1, self.player2, self.left_score,
                                         self.right_score, self.max_score, winner)

        self.update()

    def reset_ball(self):
        self.ball_x = self.width // 2
        self.ball_y = self.height // 2
        self.ball_dx = random.choice([-1, 1])
        self.ball_dy = random.choice([-1, 1]) * 0.5
        self.ball_speed_x = 4
        self.ball_speed_y = 4

    def restart_game(self):
        self.left_score = 0
        self.right_score = 0
        self.game_finished = False
        self.reset_ball()
        self.game_active = True
        self.left_up = self.left_down = self.right_up = self.right_down = False
        self.update()

    def return_to_menu(self):
        self.stop_game()
        self.return_to_menu_requested.emit()

    def closeEvent(self, event):
        self.stop_game()
        event.accept()


class MainWindow(QMainWindow):
    def __init__(self, database):
        super().__init__()
        self.database = database
        self.init_ui()

    def init_ui(self):
        self.setWindowTitle("Пинг-Понг")
        self.setFixedSize(400, 300)

        self.stacked_widget = QStackedWidget()
        self.setCentralWidget(self.stacked_widget)

        self.login_window = LoginWindow(self.database)
        self.login_window.login_success.connect(self.show_game_setup)
        self.login_window.show_registration.connect(lambda: self.stacked_widget.setCurrentIndex(1))
        self.stacked_widget.addWidget(self.login_window)

        self.registration_window = RegistrationWindow(self.database)
        self.registration_window.registration_success.connect(self.show_game_setup)
        self.registration_window.show_login.connect(lambda: self.stacked_widget.setCurrentIndex(0))
        self.stacked_widget.addWidget(self.registration_window)

        self.game_setup_window = GameSetupWindow(self.database)
        self.game_setup_window.game_setup_complete.connect(self.start_game)
        self.stacked_widget.addWidget(self.game_setup_window)

    def show_game_setup(self, player_name):
        self.game_setup_window.player1_input.setText(player_name)
        self.stacked_widget.setCurrentIndex(2)

    def start_game(self, player1, player2, max_score):
        if self.stacked_widget.count() > 3:
            old_game = self.stacked_widget.widget(3)
            self.stacked_widget.removeWidget(old_game)
            if old_game:
                old_game.deleteLater()
            
        game_window = PongGame(player1, player2, max_score, self.database)
        game_window.return_to_menu_requested.connect(lambda: self.stacked_widget.setCurrentIndex(2))
        self.stacked_widget.addWidget(game_window)
        self.stacked_widget.setCurrentIndex(3)
        self.setFixedSize(800, 600)

    def keyPressEvent(self, event):
        if event.key() == Qt.Key_Escape:
            current_index = self.stacked_widget.currentIndex()
            if current_index == 3:
                if QMessageBox.question(self, "Выход", "Выйти в меню?") == QMessageBox.Yes:
                    self.stacked_widget.setCurrentIndex(2)
                    self.setFixedSize(400, 300)
            elif current_index in [1, 2]:
                self.stacked_widget.setCurrentIndex(0)


def main():
    app = QApplication(sys.argv)
    app.setStyle('Fusion')
    
    app.setStyleSheet("""
        QMainWindow, QWidget { background-color: #F0FFE0; }
        QPushButton {
            background-color: #BFFF00; color: #000000; border: 2px solid #8FBC00;
            border-radius: 8px; padding: 10px; font-weight: bold;
        }
        QPushButton:hover { background-color: #CFFF30; }
        QPushButton:pressed { background-color: #AFEF00; }
        QLineEdit, QComboBox {
            padding: 8px; border: 2px solid #8FBC00; border-radius: 6px;
            background-color: #FFFFFF;
        }
        QLineEdit:focus { border-color: #5F7C00; background-color: #FFFFE0; }
        QLabel { color: #000000; }
        QTableWidget { background-color: #FFFFFF; border: 1px solid #8FBC00; }
        QHeaderView::section { background-color: #BFFF00; padding: 6px; }
    """)

    main_window = MainWindow(Database())
    main_window.show()
    sys.exit(app.exec_())


if __name__ == '__main__':
    main()
