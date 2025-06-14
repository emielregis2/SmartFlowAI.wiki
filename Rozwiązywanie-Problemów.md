# <span style="color: red;">Rozwiązywanie Problemów - SmartFlowAI</span>

Kompletny przewodnik po rozwiązywaniu problemów, FAQ i troubleshooting dla SmartFlowAI - od błędów instalacji po problemy z bazą danych.

## <span style="color: red;">🎯 Najczęstsze problemy</span>

Na podstawie rzeczywistych logów aplikacji i zgłoszeń użytkowników, oto **TOP 10 problemów** z rozwiązaniami:

### <span style="color: red;">⚡ Quick Fix - Pilne problemy</span>

| Problem | Objaw | Rozwiązanie | Czas |
|---------|-------|-------------|------|
| **🔑 Invalid API key** | `SupabaseException: Invalid API key` | Sprawdź klucze w `.streamlit/secrets.toml` | 2 min |
| **📦 Module not found** | `ModuleNotFoundError: No module named 'fpdf'` | `pip install fpdf2` | 1 min |
| **🗄️ Table not exists** | `relation "public.processes" does not exist` | Uruchom inicjalizację bazy | 5 min |
| **👤 User not found** | `Nie można znaleźć user_id dla test@smartflowai.pl` | Użyj `test@smartflowai.com` | 30 sek |
| **🔧 Indentation Error** | `IndentationError: expected an indented block` | Sprawdź wcięcia w kodzie | 2 min |

## <span style="color: red;">🚨 Błędy krytyczne</span>

### <span style="color: red;">1. 🔑 Problemy z kluczami API</span>

**Objaw:**
```
SupabaseException: Invalid API key
```

**Przyczyna:** Nieprawidłowe lub brakujące klucze Supabase/OpenAI

**Rozwiązanie krok po kroku:**

1. **Sprawdź plik konfiguracyjny:**
```bash
# Sprawdź czy plik istnieje
ls -la .streamlit/secrets.toml

# Sprawdź zawartość
cat .streamlit/secrets.toml
```

2. **Popraw klucze Supabase:**
```toml
# .streamlit/secrets.toml
SUPABASE_URL = "https://twoj-projekt.supabase.co"
SUPABASE_ANON_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
SUPABASE_SERVICE_ROLE_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

3. **Sprawdź klucz OpenAI:**
```toml
OPENAI_API_KEY = "sk-proj-..."
```

4. **Restart aplikacji:**
```bash
# Zatrzymaj Streamlit (Ctrl+C)
# Uruchom ponownie
streamlit run streamlit_app.py
```

**Weryfikacja:**
- ✅ Aplikacja uruchamia się bez błędów
- ✅ Możesz się zalogować
- ✅ Analiza AI działa

### <span style="color: red;">2. 📦 Brakujące moduły Python</span>

**Objaw:**
```
ModuleNotFoundError: No module named 'fpdf'
```

**Przyczyna:** Niekompletna instalacja zależności

**Rozwiązanie:**

1. **Aktywuj środowisko wirtualne:**
```bash
# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

2. **Zainstaluj brakujące moduły:**
```bash
# Konkretny moduł
pip install fpdf2

# Wszystkie zależności
pip install -r requirements.txt

# Sprawdź instalację
pip list | grep fpdf
```

3. **Sprawdź requirements.txt:**
```txt
streamlit>=1.28.0
supabase>=2.0.0
openai>=1.0.0
fpdf2>=2.7.6
python-dotenv>=1.0.0
```

**Weryfikacja:**
```python
# Test importu
python -c "from fpdf import FPDF; print('OK')"
```

### <span style="color: red;">3. 🗄️ Problemy z bazą danych</span>

**Objaw:**
```
relation "public.processes" does not exist
'SyncClient' object has no attribute 'sql'
```

**Przyczyna:** Niezainicjalizowana baza danych lub błędna konfiguracja

**Rozwiązanie:**

1. **Sprawdź połączenie z Supabase:**
```python
# test_connection.py
import streamlit as st
from supabase import create_client

url = st.secrets["SUPABASE_URL"]
key = st.secrets["SUPABASE_ANON_KEY"]

try:
    supabase = create_client(url, key)
    result = supabase.table('users').select('*').limit(1).execute()
    print("✅ Połączenie OK")
except Exception as e:
    print(f"❌ Błąd: {e}")
```

2. **Utwórz tabele w Supabase:**
```sql
-- W Supabase SQL Editor
CREATE TABLE IF NOT EXISTS users (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS business_processes (
    id SERIAL PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    title VARCHAR(500) NOT NULL,
    description TEXT NOT NULL,
    ai_analysis TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Dodaj użytkowników testowych
INSERT INTO users (id, email) VALUES 
('550e8400-e29b-41d4-a716-446655440001', 'test@smartflowai.com'),
('550e8400-e29b-41d4-a716-446655440002', 'admin@smartflowai.com'),
('550e8400-e29b-41d4-a716-446655440003', 'demo@smartflowai.com')
ON CONFLICT (email) DO NOTHING;
```

3. **Sprawdź RLS (Row Level Security):**
```sql
-- Wyłącz RLS dla testów
ALTER TABLE users DISABLE ROW LEVEL SECURITY;
ALTER TABLE business_processes DISABLE ROW LEVEL SECURITY;
```

**Weryfikacja:**
- ✅ Tabele istnieją w Supabase
- ✅ Użytkownicy testowi są dodani
- ✅ Aplikacja zapisuje procesy

### <span style="color: red;">4. 👤 Problemy z użytkownikami</span>

**Objaw:**
```
Nie można znaleźć user_id dla test@smartflowai.pl
```

**Przyczyna:** Błędny email lub brak użytkownika w bazie

**Rozwiązanie:**

1. **Użyj poprawnych emaili testowych:**
```
✅ test@smartflowai.com
✅ admin@smartflowai.com  
✅ demo@smartflowai.com
❌ test@smartflowai.pl (błędny)
```

2. **Sprawdź mapowanie użytkowników:**
```python
# W streamlit_app.py
test_user_mapping = {
    "test@smartflowai.com": "550e8400-e29b-41d4-a716-446655440001",
    "admin@smartflowai.com": "550e8400-e29b-41d4-a716-446655440002", 
    "demo@smartflowai.com": "550e8400-e29b-41d4-a716-446655440003"
}
```

3. **Dodaj nowego użytkownika:**
```sql
-- W Supabase
INSERT INTO users (email) VALUES ('nowy@email.com');
```

**Weryfikacja:**
- ✅ Logowanie działa
- ✅ Procesy są zapisywane
- ✅ Lista procesów się wyświetla

### <span style="color: red;">5. 🔧 Błędy składni Python</span>

**Objaw:**
```
IndentationError: expected an indented block after 'if' statement
IndentationError: unexpected indent
```

**Przyczyna:** Nieprawidłowe wcięcia w kodzie Python

**Rozwiązanie:**

1. **Sprawdź wcięcia w edytorze:**
```python
# ❌ Błędne wcięcia
if condition:
prompt = f"""  # Brak wcięcia

# ✅ Poprawne wcięcia  
if condition:
    prompt = f"""  # 4 spacje wcięcia
```

2. **Użyj narzędzi do sprawdzania:**
```bash
# Sprawdź składnię
python -m py_compile streamlit_app.py

# Użyj autopep8
pip install autopep8
autopep8 --in-place --aggressive streamlit_app.py
```

3. **Konfiguracja edytora:**
```json
// VS Code settings.json
{
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "editor.tabSize": 4,
    "editor.insertSpaces": true
}
```

**Weryfikacja:**
```bash
# Brak błędów składni
python -c "import streamlit_app; print('OK')"
```

## <span style="color: red;">⚠️ Problemy średnie</span>

### <span style="color: red;">6. 🌐 Problemy z CORS</span>

**Objaw:**
```
Warning: the config option 'server.enableCORS=false' is not compatible with 'server.enableXsrfProtection=true'
```

**Przyczyna:** Konflikt konfiguracji bezpieczeństwa Streamlit

**Rozwiązanie:**

1. **Utwórz plik konfiguracyjny:**
```toml
# .streamlit/config.toml
[server]
enableCORS = true
enableXsrfProtection = true
```

2. **Lub wyłącz XSRF:**
```toml
[server]
enableCORS = false
enableXsrfProtection = false
```

**Wpływ:** Tylko ostrzeżenie, nie wpływa na działanie

### <span style="color: red;">7. 🤖 Problemy z OpenAI API</span>

**Objaw:**
```
OpenAI API error: Rate limit exceeded
OpenAI API error: Invalid API key
```

**Rozwiązanie:**

1. **Sprawdź limit API:**
```python
# Dodaj retry logic
import time
from openai import OpenAI

def analyze_with_retry(prompt, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = client.chat.completions.create(...)
            return response
        except Exception as e:
            if "rate_limit" in str(e).lower():
                time.sleep(2 ** attempt)  # Exponential backoff
                continue
            raise e
```

2. **Sprawdź saldo konta:**
- Zaloguj się na platform.openai.com
- Sprawdź Usage & Billing
- Dodaj środki jeśli potrzeba

### <span style="color: red;">8. 📄 Problemy z generowaniem PDF</span>

**Objaw:**
```
UnicodeEncodeError: 'latin-1' codec can't encode character
```

**Rozwiązanie:**

1. **Użyj konwersji znaków:**
```python
def safe_text(text):
    """Konwertuje polskie znaki na ASCII"""
    replacements = {
        'ą': 'a', 'ć': 'c', 'ę': 'e', 'ł': 'l', 'ń': 'n', 
        'ó': 'o', 'ś': 's', 'ź': 'z', 'ż': 'z',
        'Ą': 'A', 'Ć': 'C', 'Ę': 'E', 'Ł': 'L', 'Ń': 'N', 
        'Ó': 'O', 'Ś': 'S', 'Ź': 'Z', 'Ż': 'Z'
    }
    for polish, ascii_char in replacements.items():
        text = text.replace(polish, ascii_char)
    return text
```

2. **Użyj fpdf2 z Unicode:**
```python
from fpdf import FPDF

pdf = FPDF()
pdf.add_font('DejaVu', '', 'DejaVuSansCondensed.ttf', uni=True)
pdf.set_font('DejaVu', '', 14)
```

## <span style="color: red;">💡 Problemy drobne</span>

### <span style="color: red;">9. 🔄 Problemy z cache</span>

**Objaw:** Stare dane, brak odświeżania

**Rozwiązanie:**
```python
# Wyczyść cache Streamlit
st.cache_data.clear()
st.cache_resource.clear()

# Lub restart aplikacji
# Ctrl+C, potem streamlit run streamlit_app.py
```

### <span style="color: red;">10. 🎨 Problemy z UI</span>

**Objaw:** Nieprawidłowe wyświetlanie, brak stylów

**Rozwiązanie:**
```python
# Wymuś odświeżenie
st.rerun()

# Sprawdź wersję Streamlit
import streamlit as st
print(st.__version__)  # Powinno być >= 1.28.0
```

## <span style="color: red;">🔍 Diagnostyka krok po kroku</span>

### <span style="color: red;">📋 Checklist diagnostyczny</span>

**Przed zgłoszeniem problemu:**

1. **Środowisko:**
   - [ ] Python 3.11+ zainstalowany
   - [ ] Środowisko wirtualne aktywne
   - [ ] Wszystkie zależności zainstalowane
   - [ ] Klucze API skonfigurowane

2. **Konfiguracja:**
   - [ ] Plik `.streamlit/secrets.toml` istnieje
   - [ ] Klucze Supabase są poprawne
   - [ ] Klucz OpenAI jest aktywny
   - [ ] Baza danych zainicjalizowana

3. **Funkcjonalność:**
   - [ ] Aplikacja uruchamia się
   - [ ] Logowanie działa
   - [ ] Analiza AI odpowiada
   - [ ] Procesy są zapisywane

### <span style="color: red;">🛠️ Narzędzia diagnostyczne</span>

**1. Test połączenia:**
```python
# test_connection.py
import streamlit as st
from supabase import create_client
from openai import OpenAI

def test_supabase():
    try:
        url = st.secrets["SUPABASE_URL"]
        key = st.secrets["SUPABASE_ANON_KEY"]
        supabase = create_client(url, key)
        result = supabase.table('users').select('*').limit(1).execute()
        print("✅ Supabase OK")
        return True
    except Exception as e:
        print(f"❌ Supabase Error: {e}")
        return False

def test_openai():
    try:
        client = OpenAI(api_key=st.secrets["OPENAI_API_KEY"])
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": "Test"}],
            max_tokens=10
        )
        print("✅ OpenAI OK")
        return True
    except Exception as e:
        print(f"❌ OpenAI Error: {e}")
        return False

if __name__ == "__main__":
    test_supabase()
    test_openai()
```

**2. Sprawdzenie logów:**
```bash
# Uruchom z logowaniem
streamlit run streamlit_app.py --logger.level=debug

# Sprawdź logi systemowe
tail -f ~/.streamlit/logs/streamlit.log
```

**3. Test środowiska:**
```python
# test_environment.py
import sys
import pkg_resources

print(f"Python: {sys.version}")
print(f"Platform: {sys.platform}")

required_packages = [
    'streamlit>=1.28.0',
    'supabase>=2.0.0', 
    'openai>=1.0.0',
    'fpdf2>=2.7.6'
]

for package in required_packages:
    try:
        pkg_resources.require(package)
        print(f"✅ {package}")
    except:
        print(f"❌ {package}")
```

## <span style="color: red;">📞 Wsparcie i pomoc</span>

### <span style="color: red;">🆘 Kiedy szukać pomocy</span>

**Skontaktuj się z supportem gdy:**
- Problem występuje mimo wykonania wszystkich kroków
- Błąd nie jest opisany w tym przewodniku  
- Potrzebujesz pomocy z konfiguracją enterprise
- Masz pytania o bezpieczeństwo danych

### <span style="color: red;">📝 Jak zgłosić problem</span>

**Szablon zgłoszenia:**
```
🐛 OPIS PROBLEMU:
[Krótki opis co się dzieje]

💻 ŚRODOWISKO:
- OS: Windows/macOS/Linux
- Python: [wersja]
- Streamlit: [wersja]
- Przeglądarka: [nazwa i wersja]

🔄 KROKI DO REPRODUKCJI:
1. [Krok 1]
2. [Krok 2] 
3. [Błąd występuje]

📋 OCZEKIWANY REZULTAT:
[Co powinno się stać]

❌ AKTUALNY REZULTAT:
[Co się dzieje zamiast tego]

📊 LOGI/BŁĘDY:
```
[Wklej pełny komunikat błędu]
```

🔧 PRÓBOWANE ROZWIĄZANIA:
[Co już próbowałeś]
```

### <span style="color: red;">🔗 Przydatne linki</span>

**Dokumentacja:**
- [Streamlit Docs](https://docs.streamlit.io/)
- [Supabase Docs](https://supabase.com/docs)
- [OpenAI API Docs](https://platform.openai.com/docs)

**Community:**
- [GitHub Issues](https://github.com/twoj-repo/SmartFlowAI/issues)
- [Discord Server](https://discord.gg/smartflowai)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/smartflowai)

**Status:**
- [Supabase Status](https://status.supabase.com/)
- [OpenAI Status](https://status.openai.com/)

## <span style="color: red;">📚 FAQ - Najczęstsze pytania</span>

### <span style="color: red;">🔧 Instalacja i konfiguracja</span>

**Q: Aplikacja nie uruchamia się po instalacji**
A: Sprawdź czy:
1. Python 3.11+ jest zainstalowany
2. Środowisko wirtualne jest aktywne
3. Wszystkie zależności są zainstalowane: `pip install -r requirements.txt`
4. Plik `.streamlit/secrets.toml` istnieje i ma poprawne klucze

**Q: Gdzie znaleźć klucze Supabase?**
A: 
1. Zaloguj się na [supabase.com](https://supabase.com)
2. Wybierz swój projekt
3. Idź do Settings → API
4. Skopiuj URL i anon key

**Q: Jak sprawdzić czy klucz OpenAI działa?**
A: Wykonaj test:
```bash
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```

### <span style="color: red;">🗄️ Baza danych</span>

**Q: Tabela "processes" nie istnieje**
A: Uruchom skrypt inicjalizacji bazy:
```sql
-- W Supabase SQL Editor
CREATE TABLE business_processes (
    id SERIAL PRIMARY KEY,
    user_id UUID,
    title VARCHAR(500),
    description TEXT,
    ai_analysis TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

**Q: Nie mogę się zalogować na konto testowe**
A: Użyj dokładnie tych danych:
- Email: `test@smartflowai.com` (nie .pl!)
- Hasło: `test123456`

**Q: Procesy nie zapisują się**
A: Sprawdź:
1. Czy jesteś zalogowany
2. Czy tabele istnieją w bazie
3. Czy RLS nie blokuje zapisu
4. Logi w konsoli przeglądarki (F12)

### <span style="color: red;">🤖 Analiza AI</span>

**Q: Analiza AI nie działa**
A: Sprawdź:
1. Klucz OpenAI w secrets.toml
2. Saldo konta OpenAI
3. Połączenie internetowe
4. Logi błędów w aplikacji

**Q: Analiza trwa bardzo długo**
A: To normalne dla głębokiej analizy (60-90s). Dla szybszej analizy wybierz "Podstawowa (szybka)".

**Q: Błąd "Rate limit exceeded"**
A: OpenAI ma limity API. Poczekaj chwilę lub zwiększ limit na platform.openai.com.

### <span style="color: red;">📄 Export i PDF</span>

**Q: PDF nie generuje się**
A: Sprawdź czy fpdf2 jest zainstalowane:
```bash
pip install fpdf2
```

**Q: Polskie znaki w PDF są błędne**
A: To ograniczenie fpdf. Aplikacja automatycznie konwertuje polskie znaki na ASCII.

**Q: Nie mogę pobrać PDF**
A: Sprawdź:
1. Czy masz procesy do eksportu
2. Czy przeglądarka nie blokuje pobierania
3. Czy masz miejsce na dysku

### <span style="color: red;">🔒 Bezpieczeństwo</span>

**Q: Czy moje dane są bezpieczne?**
A: Tak:
- Dane przechowywane w Supabase (PostgreSQL)
- Połączenia szyfrowane (HTTPS)
- Klucze API nie są udostępniane
- RLS (Row Level Security) w bazie

**Q: Czy mogę używać własnej bazy danych?**
A: Tak, zmień konfigurację Supabase na własną instancję.

**Q: Jak usunąć wszystkie moje dane?**
A: W aplikacji usuń procesy pojedynczo lub skontaktuj się z supportem.

### <span style="color: red;">⚡ Wydajność</span>

**Q: Aplikacja działa wolno**
A: Sprawdź:
1. Połączenie internetowe
2. Czy nie masz zbyt wielu procesów
3. Czy cache nie jest przepełniony: `st.cache_data.clear()`

**Q: Ile kosztuje analiza AI?**
A: ~$0.01-0.03 za analizę (zależnie od głębokości)

**Q: Czy mogę używać lokalnego AI?**
A: Obecnie tylko OpenAI API. Lokalne modele w przyszłych wersjach.

### <span style="color: red;">🔄 Aktualizacje</span>

**Q: Jak zaktualizować aplikację?**
A: 
```bash
git pull origin main
pip install -r requirements.txt --upgrade
streamlit run streamlit_app.py
```

**Q: Czy stracę dane po aktualizacji?**
A: Nie, dane są w Supabase i pozostają bezpieczne.

**Q: Jak sprawdzić wersję?**
A: Sprawdź w pliku `README.md` lub na GitHub.

---

**🎉 Nie znalazłeś rozwiązania? Skontaktuj się z nami!**

📧 Email: support@smartflowai.com  
💬 Discord: [SmartFlowAI Community](https://discord.gg/smartflowai)  
🐛 GitHub: [Zgłoś błąd](https://github.com/twoj-repo/SmartFlowAI/issues)

**Następny krok:** **[[Testowanie]]** - dowiedz się jak testować aplikację przed wdrożeniem.