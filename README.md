Pytest multi-language test

Автотест для проверки страницы товара на разных языках интерфейса.

Содержимое:

conftest.py — содержит фикстуру browser и обработчик параметра --language

test_items.py — тест проверяет, что на странице есть кнопка добавления в корзину

Как запустить тест:

Установить зависимости:
pip install selenium pytest

Запустить тест с указанием языка, например:
pytest --language=es test_items.py

Что делает тест:

Открывает страницу товара http://selenium1py.pythonanywhere.com/catalogue/coders-at-work_207/

Проверяет, что есть кнопка добавления в корзину

Работает для разных языков интерфейса (en, fr, es, ru)

Пример проверки:
pytest --language=fr test_items.py
После запуска убедитесь, что кнопка имеет текст "Ajouter au panier".
