<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Użyte API - SmartFlowAI</h1>
<h2>🔗 Przegląd architektury API</h2>
<p>SmartFlowAI wykorzystuje trzy kluczowe API do dostarczenia pełnej funkcjonalności aplikacji. Każde API pełni swoją unikalną rolę w ekosystemie aplikacji.</p>
<pre><code class="language-mermaid">graph TB
    A[Streamlit Frontend] --&gt; B[OpenAI API]
    A --&gt; C[Supabase API]
    A --&gt; D[Streamlit Cloud API]
    
    B --&gt; E[ChatGPT-4o Model]
    C --&gt; F[PostgreSQL Database]
    C --&gt; G[Authentication Service]
    D --&gt; H[Deployment &amp; Hosting]
    
    subgraph "External APIs"
        B
        C
        D
    end
    
    subgraph "Core Services"
        E
        F
        G
        H
    end
</code></pre>
<hr>
<h2>1. 🤖 OpenAI API</h2>
<h3><strong>Podstawowe informacje</strong></h3>
<ul>
<li><strong>Wersja:</strong> v1</li>
<li><strong>Model:</strong> ChatGPT-4o</li>
<li><strong>Endpoint:</strong> <code>https://api.openai.com/v1/chat/completions</code></li>
<li><strong>Autentykacja:</strong> Bearer Token (API Key)</li>
<li><strong>Rate Limit:</strong> 500 requests/minute (Tier 1)</li>
</ul>
<h3><strong>Konfiguracja</strong></h3>
<pre><code class="language-python">import openai
import streamlit as st

# Konfiguracja klienta OpenAI
openai.api_key = st.secrets["OPENAI_API_KEY"]

# Alternatywnie - explicite client setup
from openai import OpenAI
client = OpenAI(api_key=st.secrets["OPENAI_API_KEY"])
</code></pre>
<h3><strong>Główne przypadki użycia</strong></h3>
<h4><strong>1. Analiza procesów biznesowych</strong></h4>
<pre><code class="language-python">def analyze_process_with_ai(title: str, description: str) -&gt; str:
    """
    Główna funkcja aplikacji - analiza procesu przez AI
    
    Argumenty:
        title: Nazwa procesu
        description: Szczegółowy opis procesu
        
    Zwraca:
        Strukturalna analiza w formacie OCENA/PROBLEM/ROZWIĄZANIE/OSZCZĘDNOŚCI/WDROŻENIE
    """
    
    prompt = ANALYSIS_PROMPT.format(title=title, description=description)
    
    try:
        response = openai.ChatCompletion.create(
            model="gpt-4o",
            messages=[
                {
                    "role": "system",
                    "content": "Jesteś ekspertem automatyzacji procesów biznesowych w Polsce."
                },
                {
                    "role": "user",
                    "content": prompt
                }
            ],
            max_tokens=1500,
            temperature=0.7,
            top_p=1,
            frequency_penalty=0,
            presence_penalty=0,
            timeout=30
        )
        
        return response.choices[0].message.content.strip()
        
    except openai.error.RateLimitError:
        return "❌ Przekroczono limit zapytań. Spróbuj ponownie za chwilę."
    except openai.error.InvalidRequestError as e:
        return f"❌ Błąd zapytania: {str(e)}"
    except openai.error.AuthenticationError:
        return "❌ Błąd autoryzacji OpenAI. Sprawdź klucz API."
    except openai.error.ServiceUnavailableError:
        return "❌ Serwis OpenAI tymczasowo niedostępny."
    except Exception as e:
        return f"❌ Nieoczekiwany błąd: {str(e)}"
</code></pre>
<h4><strong>2. Optymalizacja kosztów</strong></h4>
<pre><code class="language-python">def get_token_count(text: str) -&gt; int:
    """Szacowanie liczby tokenów dla kalkulacji kosztów"""
    # Przybliżone szacowanie: 1 token ≈ 4 znaki dla polskiego tekstu
    return len(text) // 4

def calculate_request_cost(prompt: str, response: str) -&gt; float:
    """Oblicz przybliżony koszt zapytania OpenAI"""
    
    # Cennik GPT-4o (stan na 2024)
    INPUT_COST_PER_1K = 0.005  # $0.005 za 1K tokenów wejściowych
    OUTPUT_COST_PER_1K = 0.015  # $0.015 za 1K tokenów wyjściowych
    
    input_tokens = get_token_count(prompt)
    output_tokens = get_token_count(response)
    
    input_cost = (input_tokens / 1000) * INPUT_COST_PER_1K
    output_cost = (output_tokens / 1000) * OUTPUT_COST_PER_1K
    
    return input_cost + output_cost

# Śledzenie użycia
def track_openai_usage(prompt: str, response: str, user_email: str):
    """Śledź użycie API dla monitorowania kosztów"""
    
    cost = calculate_request_cost(prompt, response)
    tokens = get_token_count(prompt + response)
    
    # Loguj użycie (może być zapisane w bazie danych)
    usage_log = {
        "timestamp": datetime.now().isoformat(),
        "user_email": user_email,
        "tokens_used": tokens,
        "estimated_cost_usd": cost,
        "model": "gpt-4o"
    }
    
    print(f"Użycie OpenAI: {usage_log}")
</code></pre>
<h3><strong>Rate Limiting i Retry Logic</strong></h3>
<pre><code class="language-python">import time
import random
from typing import Optional

def openai_request_with_retry(
    messages: list,
    max_retries: int = 3,
    base_delay: float = 1.0
) -&gt; Optional[str]:
    """
    Zapytanie OpenAI z logiką ponawiania z wykładniczym opóźnieniem
    
    Argumenty:
        messages: Lista słowników wiadomości dla ChatCompletion
        max_retries: Maksymalna liczba prób ponowienia
        base_delay: Podstawowe opóźnienie dla wykładniczego backoff
        
    Zwraca:
        Odpowiedź AI lub None jeśli wszystkie próby zawiodły
    """
    
    for attempt in range(max_retries + 1):
        try:
            response = openai.ChatCompletion.create(
                model="gpt-4o",
                messages=messages,
                max_tokens=1500,
                temperature=0.7,
                timeout=30
            )
            
            return response.choices[0].message.content.strip()
            
        except openai.error.RateLimitError:
            if attempt &lt; max_retries:
                # Wykładniczy backoff z losowym jitterem
                delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
                st.warning(f"Przekroczono limit. Ponowna próba za {delay:.1f} sekund...")
                time.sleep(delay)
            else:
                st.error("❌ Przekroczono limit zapytań OpenAI. Spróbuj ponownie później.")
                return None
                
        except Exception as e:
            if attempt &lt; max_retries:
                st.warning(f"Błąd API: {str(e)}. Ponawiam próbę...")
                time.sleep(base_delay)
            else:
                st.error(f"❌ Błąd OpenAI API: {str(e)}")
                return None
    
    return None
</code></pre>
<h3><strong>Monitoring i Analytics</strong></h3>
<pre><code class="language-python">class OpenAIMonitor:
    def __init__(self):
        self.requests_count = 0
        self.total_tokens = 0
        self.total_cost = 0.0
        self.errors_count = 0
    
    def log_request(self, prompt: str, response: str, success: bool):
        """Loguj zapytanie OpenAI API dla monitorowania"""
        
        self.requests_count += 1
        
        if success:
            tokens = get_token_count(prompt + response)
            cost = calculate_request_cost(prompt, response)
            
            self.total_tokens += tokens
            self.total_cost += cost
        else:
            self.errors_count += 1
    
    def get_stats(self) -&gt; dict:
        """Pobierz aktualne statystyki użycia"""
        
        return {
            "total_requests": self.requests_count,
            "successful_requests": self.requests_count - self.errors_count,
            "error_rate": self.errors_count / self.requests_count if self.requests_count &gt; 0 else 0,
            "total_tokens": self.total_tokens,
            "total_cost_usd": self.total_cost,
            "avg_tokens_per_request": self.total_tokens / (self.requests_count - self.errors_count) if (self.requests_count - self.errors_count) &gt; 0 else 0
        }

# Globalna instancja monitora
openai_monitor = OpenAIMonitor()
</code></pre>
<hr>
<h2>2. 🗄️ Supabase API</h2>
<h3><strong>Podstawowe informacje</strong></h3>
<ul>
<li><strong>Wersja:</strong> v1</li>
<li><strong>Baza danych:</strong> PostgreSQL 15</li>
<li><strong>Endpoint:</strong> <code>https://[project-id].supabase.co</code></li>
<li><strong>Autentykacja:</strong> API Key + Row Level Security</li>
<li><strong>Rate Limit:</strong> 50,000 requests/month (Free tier)</li>
</ul>
<h3><strong>Konfiguracja</strong></h3>
<pre><code class="language-python">from supabase import create_client, Client
import streamlit as st

@st.cache_resource
def init_supabase() -&gt; Client:
    """Initialize Supabase client with caching"""
    
    url = st.secrets["SUPABASE_URL"]
    key = st.secrets["SUPABASE_ANON_KEY"]
    
    return create_client(url, key)

supabase = init_supabase()
</code></pre>
<h3><strong>Schema bazy danych</strong></h3>
<pre><code class="language-sql">-- Główna tabela procesów
CREATE TABLE processes (
    id BIGSERIAL PRIMARY KEY,
    user_email TEXT NOT NULL,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    ai_analysis TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indeksy dla wydajności
CREATE INDEX idx_processes_user_email ON processes(user_email);
CREATE INDEX idx_processes_created_at ON processes(created_at DESC);

-- Row Level Security
ALTER TABLE processes ENABLE ROW LEVEL SECURITY;

-- Polityki RLS
CREATE POLICY "Użytkownicy widzą własne procesy" ON processes
    FOR SELECT USING (auth.email() = user_email);

CREATE POLICY "Użytkownicy dodają własne procesy" ON processes
    FOR INSERT WITH CHECK (auth.email() = user_email);

CREATE POLICY "Użytkownicy edytują własne procesy" ON processes
    FOR UPDATE USING (auth.email() = user_email);

CREATE POLICY "Użytkownicy usuwają własne procesy" ON processes
    FOR DELETE USING (auth.email() = user_email);

-- Trigger dla updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$ language 'plpgsql';

CREATE TRIGGER update_processes_updated_at 
    BEFORE UPDATE ON processes 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
</code></pre>
<h3><strong>CRUD Operations</strong></h3>
<h4><strong>1. Create Process</strong></h4>
<pre><code class="language-python">def create_process(title: str, description: str, user_email: str) -&gt; Optional[dict]:
    """
    Utwórz nowy proces w bazie danych
    
    Argumenty:
        title: Nazwa procesu
        description: Opis procesu
        user_email: Email użytkownika z autentykacji
        
    Zwraca:
        Słownik utworzonego procesu lub None w przypadku błędu
    """
    
    try:
        result = supabase.table("processes").insert({
            "title": title.strip(),
            "description": description.strip(),
            "user_email": user_email,
            "ai_analysis": None
        }).execute()
        
        if result.data:
            st.success("✅ Proces został zapisany!")
            return result.data[0]
        else:
            st.error("❌ Błąd podczas zapisywania procesu")
            return None
            
    except Exception as e:
        st.error(f"❌ Błąd bazy danych: {str(e)}")
        return None
</code></pre>
<h4><strong>2. Read Processes</strong></h4>
<pre><code class="language-python">def get_user_processes(user_email: str, limit: int = 50) -&gt; list:
    """
    Pobierz wszystkie procesy dla określonego użytkownika
    
    Argumenty:
        user_email: Email użytkownika
        limit: Maksymalna liczba procesów do zwrócenia
        
    Zwraca:
        Lista słowników procesów
    """
    
    try:
        result = supabase.table("processes").select("*").eq(
            "user_email", user_email
        ).order("created_at", desc=True).limit(limit).execute()
        
        return result.data if result.data else []
        
    except Exception as e:
        st.error(f"❌ Błąd podczas pobierania procesów: {str(e)}")
        return []

def get_process_by_id(process_id: int, user_email: str) -&gt; Optional[dict]:
    """Get specific process by ID (with user validation)"""
    
    try:
        result = supabase.table("processes").select("*").eq(
            "id", process_id
        ).eq("user_email", user_email).execute()
        
        return result.data[0] if result.data else None
        
    except Exception as e:
        st.error(f"❌ Błąd podczas pobierania procesu: {str(e)}")
        return None
</code></pre>
<h4><strong>3. Update Process</strong></h4>
<pre><code class="language-python">def update_process_analysis(process_id: int, analysis: str, user_email: str) -&gt; bool:
    """
    Update process with AI analysis
    
    Args:
        process_id: Process ID to update
        analysis: AI analysis result
        user_email: User's email for security validation
        
    Returns:
        True if successful, False otherwise
    """
    
    try:
        result = supabase.table("processes").update({
            "ai_analysis": analysis
        }).eq("id", process_id).eq("user_email", user_email).execute()
        
        if result.data:
            st.success("✅ Analiza została zapisana!")
            return True
        else:
            st.error("❌ Błąd podczas aktualizacji procesu")
            return False
            
    except Exception as e:
        st.error(f"❌ Błąd podczas aktualizacji: {str(e)}")
        return False

def update_process_title_description(
    process_id: int, 
    title: str, 
    description: str, 
    user_email: str
) -&gt; bool:
    """Update process title and description"""
    
    try:
        result = supabase.table("processes").update({
            "title": title.strip(),
            "description": description.strip()
        }).eq("id", process_id).eq("user_email", user_email).execute()
        
        return bool(result.data)
        
    except Exception as e:
        st.error(f"❌ Błąd podczas edycji procesu: {str(e)}")
        return False
</code></pre>
<h4><strong>4. Delete Process</strong></h4>
<pre><code class="language-python">def delete_process(process_id: int, user_email: str) -&gt; bool:
    """
    Delete process from database
    
    Args:
        process_id: Process ID to delete
        user_email: User's email for security validation
        
    Returns:
        True if successful, False otherwise
    """
    
    try:
        result = supabase.table("processes").delete().eq(
            "id", process_id
        ).eq("user_email", user_email).execute()
        
        if result.data:
            st.success("✅ Proces został usunięty!")
            return True
        else:
            st.warning("⚠️ Nie znaleziono procesu do usunięcia")
            return False
            
    except Exception as e:
        st.error(f"❌ Błąd podczas usuwania: {str(e)}")
        return False
</code></pre>
<h3><strong>Authentication API</strong></h3>
<h4><strong>1. Login</strong></h4>
<pre><code class="language-python">def login_user(email: str, password: str) -&gt; bool:
    """
    Uwierzytelnij użytkownika z Supabase Auth
    
    Argumenty:
        email: Email użytkownika
        password: Hasło użytkownika
        
    Zwraca:
        True w przypadku sukcesu, False w przeciwnym razie
    """
    
    try:
        response = supabase.auth.sign_in_with_password({
            "email": email,
            "password": password
        })
        
        if response.user:
            # Zapisz użytkownika w session state
            st.session_state.user = response.user
            st.session_state.authenticated = True
            st.session_state.user_email = response.user.email
            
            st.success(f"✅ Zalogowano jako: {response.user.email}")
            return True
        else:
            st.error("❌ Nieprawidłowe dane logowania")
            return False
            
    except Exception as e:
        st.error(f"❌ Błąd logowania: {str(e)}")
        return False
</code></pre>
<h4><strong>2. Registration</strong></h4>
<pre><code class="language-python">def register_user(email: str, password: str) -&gt; bool:
    """
    Zarejestruj nowego użytkownika z Supabase Auth
    
    Argumenty:
        email: Email użytkownika
        password: Hasło użytkownika
        
    Zwraca:
        True w przypadku sukcesu, False w przeciwnym razie
    """
    
    try:
        response = supabase.auth.sign_up({
            "email": email,
            "password": password
        })
        
        if response.user:
            st.success("✅ Konto zostało utworzone! Sprawdź email w celu potwierdzenia.")
            return True
        else:
            st.error("❌ Błąd podczas tworzenia konta")
            return False
            
    except Exception as e:
        st.error(f"❌ Błąd rejestracji: {str(e)}")
        return False
</code></pre>
<h4><strong>3. Logout</strong></h4>
<pre><code class="language-python">def logout_user():
    """Sign out user and clear session"""
    
    try:
        supabase.auth.sign_out()
        
        # Clear session state
        st.session_state.authenticated = False
        st.session_state.user = None
        st.session_state.user_email = None
        
        st.success("✅ Wylogowano pomyślnie")
        st.rerun()
        
    except Exception as e:
        st.error(f"❌ Błąd podczas wylogowania: {str(e)}")
</code></pre>
<h3><strong>Database Analytics</strong></h3>
<pre><code class="language-python">def get_user_statistics(user_email: str) -&gt; dict:
    """Get user's usage statistics"""
    
    try:
        # Całkowita liczba procesów
        total_result = supabase.table("processes").select(
            "id", count="exact"
        ).eq("user_email", user_email).execute()
        
        # Procesy z analizą
        analyzed_result = supabase.table("processes").select(
            "id", count="exact"
        ).eq("user_email", user_email).not_.is_("ai_analysis", "null").execute()
        
        # Ostatnie procesy (ostatnie 30 dni)
        thirty_days_ago = (datetime.now() - timedelta(days=30)).isoformat()
        recent_result = supabase.table("processes").select(
            "id", count="exact"
        ).eq("user_email", user_email).gte("created_at", thirty_days_ago).execute()
        
        return {
            "total_processes": total_result.count,
            "analyzed_processes": analyzed_result.count,
            "recent_processes": recent_result.count,
            "analysis_rate": analyzed_result.count / total_result.count if total_result.count &gt; 0 else 0
        }
        
    except Exception as e:
        st.error(f"❌ Błąd podczas pobierania statystyk: {str(e)}")
        return {
            "total_processes": 0,
            "analyzed_processes": 0,
            "recent_processes": 0,
            "analysis_rate": 0
        }
</code></pre>
<hr>
<h2>3. 🚀 Streamlit API</h2>
<h3><strong>Podstawowe informacje</strong></h3>
<ul>
<li><strong>Framework:</strong> Streamlit 1.28+</li>
<li><strong>Deployment:</strong> Streamlit Cloud</li>
<li><strong>WebSocket:</strong> Automatyczne ponowne łączenie</li>
<li><strong>Session State:</strong> Zarządzanie stanem po stronie serwera</li>
</ul>
<h3><strong>Główne komponenty API</strong></h3>
<h4><strong>1. Zarządzanie Session State</strong></h4>
<pre><code class="language-python">def init_session_state():
    """Inicjalizuj wszystkie zmienne session state"""
    
    # Stan autentykacji
    if 'authenticated' not in st.session_state:
        st.session_state.authenticated = False
    if 'user' not in st.session_state:
        st.session_state.user = None
    if 'user_email' not in st.session_state:
        st.session_state.user_email = None
    
    # Stan aplikacji
    if 'processes' not in st.session_state:
        st.session_state.processes = []
    if 'current_process' not in st.session_state:
        st.session_state.current_process = None
    if 'analysis_in_progress' not in st.session_state:
        st.session_state.analysis_in_progress = False

def clear_session_state():
    """Wyczyść cały session state (dla wylogowania)"""
    
    for key in st.session_state.keys():
        del st.session_state[key]
</code></pre>
<h4><strong>2. Komponenty UI</strong></h4>
<pre><code class="language-python">def render_header():
    """Renderuj nagłówek aplikacji"""
    
    st.set_page_config(
        page_title="SmartFlowAI",
        page_icon="🤖",
        layout="wide",
        initial_sidebar_state="expanded"
    )
    
    st.title("🤖 SmartFlowAI")
    st.markdown("*Analizuj procesy biznesowe przez AI i otrzymuj konkretne rekomendacje automatyzacji*")
    
    # Informacje o użytkowniku w sidebarze
    if st.session_state.authenticated:
        st.sidebar.success(f"Zalogowany: {st.session_state.user_email}")
        if st.sidebar.button("🚪 Wyloguj"):
            logout_user()

def render_process_form():
    """Renderuj formularz tworzenia procesu"""
    
    with st.form("process_form", clear_on_submit=True):
        st.subheader("📝 Dodaj nowy proces")
        
        col1, col2 = st.columns([1, 2])
        
        with col1:
            title = st.text_input(
                "Nazwa procesu",
                placeholder="np. Wystawianie faktur",
                help="Krótka nazwa opisująca proces"
            )
        
        with col2:
            description = st.text_area(
                "Szczegółowy opis procesu",
                placeholder="Opisz krok po kroku jak wygląda Twój proces...",
                height=100,
                help="Im więcej szczegółów, tym lepsza analiza AI"
            )
        
        submitted = st.form_submit_button(
            "🚀 Analizuj przez AI",
            use_container_width=True,
            type="primary"
        )
        
        if submitted:
            if title and description:
                return title, description
            else:
                st.error("❌ Wypełnij wszystkie pola!")
                return None, None
    
    return None, None

def render_process_list():
    """Renderuj listę procesów użytkownika"""
    
    processes = get_user_processes(st.session_state.user_email)
    
    if not processes:
        st.info("📝 Nie masz jeszcze żadnych procesów. Dodaj pierwszy proces powyżej!")
        return
    
    st.subheader(f"📋 Twoje procesy ({len(processes)})")
    
    for process in processes:
        with st.expander(f"🔄 {process['title']}", expanded=False):
            
            col1, col2, col3 = st.columns([3, 1, 1])
            
            with col1:
                st.markdown(f"**Opis:** {process['description'][:200]}...")
                st.caption(f"Utworzony: {process['created_at'][:10]}")
            
            with col2:
                if process['ai_analysis']:
                    st.success("✅ Przeanalizowane")
                else:
                    st.warning("⏳ Oczekuje analizy")
            
            with col3:
                if st.button(f"🗑️ Usuń", key=f"delete_{process['id']}"):
                    if delete_process(process['id'], st.session_state.user_email):
                        st.rerun()
            
            # Pokaż analizę jeśli dostępna
            if process['ai_analysis']:
                st.markdown("### 🤖 Analiza AI:")
                st.markdown(process['ai_analysis'])
</code></pre>
<h4><strong>3. Postęp i stany ładowania</strong></h4>
<pre><code class="language-python">def show_analysis_progress():
    """Pokaż pasek postępu podczas analizy AI"""
    
    progress_bar = st.progress(0)
    status_text = st.empty()
    
    steps = [
        "🔍 Analizowanie procesu...",
        "🤖 Generowanie rekomendacji...",
        "💡 Przygotowywanie rozwiązań...",
        "✅ Finalizowanie analizy..."
    ]
    
    for i, step in enumerate(steps):
        status_text.text(step)
        progress_bar.progress((i + 1) / len(steps))
        time.sleep(0.5)  # Symulacja czasu przetwarzania
    
    progress_bar.empty()
    status_text.empty()

@st.cache_data(ttl=300)  # Cache na 5 minut
def load_process_data(user_email: str):
    """Funkcja z cache do ładowania procesów użytkownika"""
    return get_user_processes(user_email)

def handle_long_running_task(task_func, *args, **kwargs):
    """Obsługa długotrwałych zadań z odpowiednim UI feedback"""
    
    with st.spinner("🔄 Przetwarzanie..."):
        try:
            result = task_func(*args, **kwargs)
            return result
        except Exception as e:
            st.error(f"❌ Błąd: {str(e)}")
            return None
</code></pre>
<h3><strong>Niestandardowe style CSS</strong></h3>
<pre><code class="language-python">def apply_custom_styling():
    """Zastosuj niestandardowe style CSS do aplikacji"""
    
    st.markdown("""
    &lt;style&gt;
    /* Główne style aplikacji */
    .main {
        padding-top: 2rem;
    }
    
    /* Style kart procesów */
    .process-card {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        padding: 1rem;
        border-radius: 10px;
        margin: 0.5rem 0;
        color: white;
    }
    
    /* Style analizy AI */
    .ai-analysis {
        background-color: #f0f2f6;
        padding: 1rem;
        border-radius: 8px;
        border-left: 4px solid #0066cc;
        margin: 1rem 0;
    }
    
    /* Style wiadomości sukcesu */
    .success-msg {
        background-color: #d4edda;
        color: #155724;
        padding: 0.75rem;
        border-radius: 5px;
        border: 1px solid #c3e6cb;
    }
    
    /* Style wiadomości błędu */
    .error-msg {
        background-color: #f8d7da;
        color: #721c24;
        padding: 0.75rem;
        border-radius: 5px;
        border: 1px solid #f5c6cb;
    }
    
    /* Ukryj domyślne elementy Streamlit */
    #MainMenu {visibility: hidden;}
    footer {visibility: hidden;}
    header {visibility: hidden;}
    
    /* Niestandardowe style przycisków */
    .stButton &gt; button {
        background: linear-gradient(90deg, #0066cc, #0052a3);
        color: white;
        border: none;
        border-radius: 5px;
        padding: 0.5rem 1rem;
        font-weight: bold;
        transition: all 0.3s;
    }
    
    .stButton &gt; button:hover {
        background: linear-gradient(90deg, #0052a3, #003d7a);
        transform: translateY(-2px);
    }
    &lt;/style&gt;
    """, unsafe_allow_html=True)
</code></pre>
<hr>
<h2>4. 📊 Monitorowanie wydajności API</h2>
<h3><strong>Śledzenie czasu odpowiedzi</strong></h3>
<pre><code class="language-python">import time
from functools import wraps

def track_api_performance(api_name: str):
    """Dekorator do śledzenia wydajności wywołań API"""
    
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            start_time = time.time()
            
            try:
                result = func(*args, **kwargs)
                success = True
            except Exception as e:
                result = None
                success = False
                raise e
            finally:
                end_time = time.time()
                duration = end_time - start_time
                
                # Loguj metryki wydajności
                log_api_performance(api_name, duration, success)
            
            return result
        return wrapper
    return decorator

def log_api_performance(api_name: str, duration: float, success: bool):
    """Loguj metryki wydajności API"""
    
    metrics = {
        "api_name": api_name,
        "duration_seconds": round(duration, 3),
        "success": success,
        "timestamp": datetime.now().isoformat()
    }
    
    # Może być wysłane do serwisu monitorowania
    print(f"Wydajność API: {metrics}")

# Przykłady użycia
@track_api_performance("openai")
def analyze_process_tracked(title: str, description: str) -&gt; str:
    return analyze_process_with_ai(title, description)

@track_api_performance("supabase")
def create_process_tracked(title: str, description: str, user_email: str) -&gt; dict:
    return create_process(title, description, user_email)
</code></pre>
<h3><strong>Endpointy sprawdzania zdrowia</strong></h3>
<pre><code class="language-python">def check_all_apis_health() -&gt; dict:
    """Sprawdź stan zdrowia wszystkich zewnętrznych API"""
    
    health_status = {
        "openai": check_openai_health(),
        "supabase": check_supabase_health(),
        "overall": "healthy"
    }
    
    # Określ ogólny stan zdrowia
    if not all(health_status[api] for api in ["openai", "supabase"]):
        health_status["overall"] = "degraded"
    
    return health_status

def check_openai_health() -&gt; bool:
    """Szybkie sprawdzenie zdrowia OpenAI API"""
    
    try:
        # Proste zapytanie o listę modeli (szybkie i tanie)
        openai.Model.list()
        return True
    except Exception:
        return False

def check_supabase_health() -&gt; bool:
    """Szybkie sprawdzenie zdrowia Supabase"""
    
    try:
        # Proste zapytanie do sprawdzenia połączenia z bazą
        result = supabase.table("processes").select("id").limit(1).execute()
        return True
    except Exception:
        return False

def render_health_dashboard():
    """Renderuj dashboard zdrowia API w Streamlit"""
    
    if st.button("🔍 Sprawdź stan API"):
        health = check_all_apis_health()
        
        col1, col2, col3 = st.columns(3)
        
        with col1:
            status = "✅ Zdrowe" if health["openai"] else "❌ Błąd"
            st.metric("OpenAI API", status)
        
        with col2:
            status = "✅ Zdrowe" if health["supabase"] else "❌ Błąd"
            st.metric("Supabase API", status)
        
        with col3:
            overall_status = {
                "healthy": "✅ Wszystkie systemy działają",
                "degraded": "⚠️ Wykryto problemy"
            }
            st.metric("Stan ogólny", overall_status[health["overall"]])
</code></pre>
<hr>
<h2>5. 🔒 Bezpieczeństwo i najlepsze praktyki</h2>
<h3><strong>Zarządzanie kluczami API</strong></h3>
<pre><code class="language-python">def validate_api_configuration():
    """Sprawdź, czy wszystkie wymagane klucze API są obecne i prawidłowe"""
    
    required_secrets = {
        "SUPABASE_URL": "URL projektu Supabase",
        "SUPABASE_ANON_KEY": "Klucz anonimowy Supabase",
        "OPENAI_API_KEY": "Klucz API OpenAI"
    }
    
    missing_secrets = []
    
    for secret_name, description in required_secrets.items():
        if secret_name not in st.secrets:
            missing_secrets.append(f"{secret_name} ({description})")
    
    if missing_secrets:
        st.error(f"❌ Brakujące zmienne środowiskowe:\n" + "\n".join(missing_secrets))
        st.stop()
    
    # Walidacja formatu klucza OpenAI
    openai_key = st.secrets["OPENAI_API_KEY"]
    if not openai_key.startswith("sk-"):
        st.error("❌ Nieprawidłowy format klucza OpenAI API")
        st.stop()
    
    # Walidacja formatu URL Supabase
    supabase_url = st.secrets["SUPABASE_URL"]
    if not supabase_url.startswith("https://") or ".supabase.co" not in supabase_url:
        st.error("❌ Nieprawidłowy format URL Supabase")
        st.stop()

# Wywołaj walidację przy starcie aplikacji
validate_api_configuration()
</code></pre>
<h3><strong>Ograniczanie częstotliwości</strong></h3>
<pre><code class="language-python">from collections import defaultdict, deque
import time

class APIRateLimiter:
    def __init__(self, max_requests: int = 10, time_window: int = 60):
        self.max_requests = max_requests
        self.time_window = time_window
        self.requests = defaultdict(deque)
    
    def is_allowed(self, user_id: str) -&gt; bool:
        """Sprawdź, czy użytkownik może wykonać kolejne zapytanie API"""
        
        now = time.time()
        user_requests = self.requests[user_id]
        
        # Usuń stare zapytania spoza okna czasowego
        while user_requests and user_requests[0] &lt;= now - self.time_window:
            user_requests.popleft()
        
        # Sprawdź, czy nie przekroczono limitu
        if len(user_requests) &gt;= self.max_requests:
            return False
        
        # Dodaj bieżące zapytanie
        user_requests.append(now)
        return True
    
    def get_reset_time(self, user_id: str) -&gt; int:
        """Pobierz sekundy do resetu limitu częstotliwości"""
        
        user_requests = self.requests[user_id]
        if not user_requests:
            return 0
        
        oldest_request = user_requests[0]
        reset_time = oldest_request + self.time_window
        
        return max(0, int(reset_time - time.time()))

# Globalne ograniczniki częstotliwości
openai_rate_limiter = APIRateLimiter(max_requests=5, time_window=300)  # 5 zapytań na 5 minut
supabase_rate_limiter = APIRateLimiter(max_requests=100, time_window=60)  # 100 zapytań na minutę

def rate_limited_openai_request(user_email: str, *args, **kwargs):
    """Zapytanie OpenAI z ograniczeniem częstotliwości"""
    
    if not openai_rate_limiter.is_allowed(user_email):
        reset_time = openai_rate_limiter.get_reset_time(user_email)
        st.error(f"❌ Przekroczono limit zapytań AI. Spróbuj ponownie za {reset_time} sekund.")
        return None
    
    return analyze_process_with_ai(*args, **kwargs)
</code></pre>
<hr>
<h2>📈 Podsumowanie użycia API</h2>
<h3><strong>Kluczowe metryki:</strong></h3>

API | Średni czas odpowiedzi | Limit częstotliwości | Koszt miesięczny
-- | -- | -- | --
OpenAI GPT-4o | 3-8 sekund | 500 żądań/min | $5-20
Supabase DB | 100-300ms | 50K żądań/miesiąc | $0 (darmowy)
Streamlit Cloud | N/D | Bez ograniczeń | $0 (darmowy)


<h3><strong>Zaimplementowane najlepsze praktyki:</strong></h3>
<ul>
<li>✅ <strong>Obsługa błędów</strong>: Kompleksowy try-catch dla wszystkich wywołań API</li>
<li>✅ <strong>Ograniczanie częstotliwości</strong>: Zabezpieczenie przed przekroczeniem limitów</li>
<li>✅ <strong>Logika ponawiania</strong>: Wykładniczy backoff dla błędów przejściowych</li>
<li>✅ <strong>Cache'owanie</strong>: Optymalizacja wydajności i kosztów</li>
<li>✅ <strong>Monitorowanie</strong>: Śledzenie użycia i metryk wydajności</li>
<li>✅ <strong>Bezpieczeństwo</strong>: Właściwe zarządzanie kluczami API i walidacja</li>
<li>✅ <strong>RLS</strong>: Row Level Security dla izolacji danych</li>
</ul>
<h3><strong>Przyszłe ulepszenia:</strong></h3>
<ul>
<li>🔄 <strong>API Gateway</strong>: Scentralizowane zarządzanie API</li>
<li>📊 <strong>Zaawansowana analityka</strong>: Szczegółowa analityka użycia</li>
<li>🔄 <strong>Load Balancing</strong>: Wielu dostawców API dla niezawodności</li>
<li>🔒 <strong>Ulepszone bezpieczeństwo</strong>: Rotacja kluczy API i zaawansowana autoryzacja</li>
</ul>
<hr>
<p>Ta dokumentacja stanowi kompletny przewodnik po wszystkich API wykorzystywanych w SmartFlowAI, oferując zarówno praktyczne przykłady implementacji, jak i produkcyjnie gotowe najlepsze praktyki.</p></body></html><!--EndFragment-->
</body>
</html>