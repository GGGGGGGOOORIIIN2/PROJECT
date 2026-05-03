# Проект
main.py
import sys
import json
from dataclasses import dataclass, asdict
from typing import List

from PyQt5.QtWidgets import (
    QApplication, QWidget, QLabel, QLineEdit, QComboBox, QSpinBox,
    QPushButton, QTableWidget, QTableWidgetItem, QVBoxLayout, QHBoxLayout,
    QFileDialog, QMessageBox, QHeaderView
)

DATA_FILE = "movies.json"

@dataclass
class Movie:
    title: str
    genre: str
    year: int
    rating: float

class MovieLibrary(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("Movie Library")
        self.movies: List[Movie] = []
        self.init_ui()
        self.load_data()

    def init_ui(self):
        # Формы ввода
        self.title_input = QLineEdit()
        self.genre_input = QComboBox()
        self.genre_input.addItems(["Action", "Comedy", "Drama", "Horror", "Sci-Fi", "Documentary"])
        self.year_input = QLineEdit()
        self.rating_input = QLineEdit()

        add_button = QPushButton("Добавить фильм")
        add_button.clicked.connect(self.add_movie)

        # Таблица
        self.table = QTableWidget(0, 4)
        self.table.setHorizontalHeaderLabels(["Название", "Жанр", "Год", "Рейтинг"])
        self.table.horizontalHeader().setSectionResizeMode(QHeaderView.Stretch)

        # Фильтры
        self.filter_genre = QComboBox()
        self.filter_genre.addItem("Все жанры")
        self.filter_genre.addItems(["Action", "Comedy", "Drama", "Horror", "Sci-Fi", "Documentary"])
        self.filter_genre.currentIndexChanged.connect(self.refresh_table)

        self.filter_year = QLineEdit()
        self.filter_year.setPlaceholderText("Год (пример: 2020)")
        self.filter_year.textChanged.connect(self.refresh_table)

        # Лайауты
        form_layout = QHBoxLayout()
        form_layout.addWidget(QLabel("Название"))
        form_layout.addWidget(self.title_input)
        form_layout.addWidget(QLabel("Жанр"))
        form_layout.addWidget(self.genre_input)
        form_layout.addWidget(QLabel("Год выпуска"))
        form_layout.addWidget(self.year_input)
        form_layout.addWidget(QLabel("Рейтинг"))
        form_layout.addWidget(self.rating_input)
        form_layout.addWidget(add_button)

        filter_layout = QHBoxLayout()
        filter_layout.addWidget(QLabel("Фильтр по жанру:"))
        filter_layout.addWidget(self.filter_genre)
        filter_layout.addWidget(QLabel("Фильтр по году:"))
        filter_layout.addWidget(self.filter_year)

        main_layout = QVBoxLayout()
        main_layout.addLayout(form_layout)
        main_layout.addLayout(filter_layout)
        main_layout.addWidget(self.table)

        self.setLayout(main_layout)

    def add_movie(self):
        title = self.title_input.text().strip()
        genre = self.genre_input.currentText()
        year_text = self.year_input.text().strip()
        rating_text = self.rating_input.text().strip()

        # Валидация
        if not title:
            self.show_error("Название не может быть пустым.")
            return

        if not year_text.isdigit():
            self.show_error("Год выпуска должен быть числом.")
            return

        try:
            year = int(year_text)
        except ValueError:
            self.show_error("Год выпуска должен быть числом.")
            return

        try:
            rating = float(rating_text)
        except ValueError:
            self.show_error("Рейтинг должен быть числом от 0 до 10.")
            return

        if not (0 <= rating <= 10):
            self.show_error("Рейтинг должен быть в диапазоне 0…10.")
            return

        movie = Movie(title=title, genre=genre, year=year, rating=rating)
        self.movies.append(movie)

        self.title_input.clear()
        self.year_input.clear()
        self.rating_input.clear()

        self.refresh_table()

        self.save_data()

    def refresh_table(self):
        genre_filter = self.filter_genre.currentText()
        year_filter = self.filter_year.text().strip()

        filtered = []
        for m in self.movies:
            if genre_filter != "Все жанры" and m.genre != genre_filter:
                continue
            if year_filter and str(m.year) != year_filter:
                continue
            filtered.append(m)

        self.table.setRowCount(len(filtered))
        for row, m in enumerate(filtered):
            self.table.setItem(row, 0, QTableWidgetItem(m.title))
            self.table.setItem(row, 1, QTableWidgetItem(m.genre))
            self.table.setItem(row, 2, QTableWidgetItem(str(m.year)))
            self.table.setItem(row, 3, QTableWidgetItem(f"{m.rating:.1f}"))

    def show_error(self, msg: str):
        QMessageBox.critical(self, "Ошибка", msg)

    def save_data(self):
        data = [asdict(m) for m in self.movies]
        try:
            with open(DATA_FILE, "w", encoding="utf-8") as f:
                json.dump(data, f, ensure_ascii=False, indent=2)
        except Exception as e:
            self.show_error(f"Не удалось сохранить данные: {e}")

    def load_data(self):
        try:
            with open(DATA_FILE, "r", encoding="utf-8") as f:
                data = json.load(f)
            self.movies = [Movie(**d) for d in data]
            self.refresh_table()
        except FileNotFoundError:
            pass  # первый запуск
        except Exception as e:
            self.show_error(f"Не удалось загрузить данные: {e}")

def main():
    app = QApplication(sys.argv)
    win = MovieLibrary()
    win.resize(900, 500)
    win.show()
    sys.exit(app.exec_())

if __name__ == "__main__":
    main()
