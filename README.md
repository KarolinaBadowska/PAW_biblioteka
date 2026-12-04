# Biblioteka

Projekt ćwiczeniowy z przedmiotu Projektowanie aplikacji webowych — Lab 01–11.

HTML, CSS, Django, SQLite, ORM, formularze i walidacja.

## Uruchomienie (Windows PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py check
python manage.py runserver
```

Otwórz http://127.0.0.1:8000/. Baza jest początkowo pusta. Dodaj autora, a następnie książkę. Panel administratora: `python manage.py createsuperuser`, następnie `/admin/`.

Zadania dodatkowe nie zostały osobno realizowane. Szablony kontaktu, rejestracji i strony o bibliotece zachowano tam, gdzie późniejsze główne instrukcje odwołują się do tych plików.

## Wykorzystanie AI

AI wykorzystano do zebrania i połączenia przykładów z materiałów dydaktycznych. Projekt służy ćwiczeniom, nie zaliczeniu.
