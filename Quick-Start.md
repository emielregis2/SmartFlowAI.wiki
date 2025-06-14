# Quick Start - SmartFlowAI

Uruchom **SmartFlowAI** w 5 minut! 🚀

## 📋 Wymagania

- **Python 3.11+**
- **Git**
- **Konto Supabase** (darmowe)
- **Klucz OpenAI API** (płatny)

## ⚡ Szybka instalacja

### 1. Klonowanie repozytorium
```bash
git clone https://github.com/emielregis2/SmartFlowAI.git
cd SmartFlowAI
```

### 2. Instalacja zależności
```bash
pip install -r requirements.txt
```

### 3. Konfiguracja kluczy API

Utwórz plik `.streamlit/secrets.toml`:
```toml
# Supabase Configuration
SUPABASE_URL = "https://twoj-projekt.supabase.co"
SUPABASE_ANON_KEY = "twoj_anon_key"
SUPABASE_SERVICE_ROLE_KEY = "twoj_service_role_key"

# OpenAI Configuration  
OPENAI_API_KEY = "sk-twoj_openai_klucz"

# Demo Mode
DEMO_MODE = false
```

### 4. Konfiguracja bazy danych

Przejdź do **Supabase Dashboard** → **SQL Editor** i uruchom:
```sql
-- Skopiuj i wklej zawartość pliku supabase_setup.sql
```

Lub użyj gotowego skryptu:
```bash
# Plik supabase_setup.sql zawiera kompletną konfigurację bazy
```

### 5. Uruchomienie aplikacji
```bash
streamlit run streamlit_app.py
```

Aplikacja będzie dostępna pod adresem: **http://localhost:8501**

## 🔑 Konta testowe

Po uruchomieniu możesz się zalogować używając:

- **Email:** `test@smartflowai.com` **Hasło:** `test123456`
- **Email:** `admin@smartflowai.com` **Hasło:** `test123456`
- **Email:** `demo@smartflowai.com` **Hasło:** `test123456`

## 🎯 Pierwszy test

1. **Zaloguj się** używając konta testowego
2. **Kliknij "➕ Dodaj nowy proces"**
3. **Wprowadź przykładowy proces:**
   - **Nazwa:** "Wystawianie faktur"
   - **Opis:** "Ręczne przepisywanie danych z 3 systemów do szablonu Word, obliczanie VAT, wysyłanie mailem"
   - **Głębokość:** Pogłębiona
   - **Firma:** 11-50 osób
   - **Branża:** Księgowość
   - **Budżet:** 500-2000 zł/mies
4. **Kliknij "🤖 Analizuj proces"**
5. **Poczekaj na analizę AI** (30-60 sekund)
6. **Zobacz szczegółowe rekomendacje!**

## 🔧 Rozwiązywanie problemów

### Problem: "Invalid API key"
- Sprawdź czy klucze w `secrets.toml` są poprawne
- Upewnij się, że nie ma spacji na początku/końcu kluczy

### Problem: "Module not found"
```bash
pip install -r requirements.txt
```

### Problem: "Table does not exist"
- Uruchom skrypt `supabase_setup.sql` w Supabase SQL Editor
- Sprawdź czy projekt Supabase jest aktywny

### Problem: Aplikacja nie startuje
```bash
# Sprawdź logi
streamlit run streamlit_app.py --logger.level debug
```

## 📚 Co dalej?

Po uruchomieniu aplikacji sprawdź:

- **[[Analiza Procesów]]** - Jak działa analiza AI
- **[[Zarządzanie Procesami]]** - Pełne możliwości aplikacji
- **[[Export i Raporty]]** - Generowanie PDF i raportów
- **[[Przykłady Użycia]]** - Rzeczywiste scenariusze biznesowe

## 🆘 Potrzebujesz pomocy?

- Sprawdź **[[FAQ]]**
- Zobacz **[[Rozwiązywanie Problemów]]**
- Utwórz **[Issue na GitHub](https://github.com/emielregis2/SmartFlowAI/issues)**

---

**Gratulacje! SmartFlowAI jest gotowy do użycia!** 🎉

Następny krok: **[[Analiza Procesów]]** - dowiedz się jak maksymalnie wykorzystać AI do analizy procesów biznesowych.