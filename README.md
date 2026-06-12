# Aria: Premium AI Rewards Concierge 🎁

Aria is a premium conversational AI rewards concierge built for loyalty programs. Aria helps members track their points balance, check points expiry, search for eligible rewards based on regional and tier constraints, and instantly redeem vouchers.

The application features live AI reasoning (using Anthropic Claude and Groq Llama), a fallback high-fidelity local simulator, and cloud database persistence (Supabase).

---

## Key Features

1. **User-Specific Inventory & Isolation**:
   - Each user profile has an isolated `available_rewards` catalog.
   - Upon a successful redemption, the reward is deleted directly from their database catalog so that it will not affect other members and cannot be double-redeemed.
   
2. **Dynamic Frontend Card Hiding**:
   - The React chatbot interface extracts and renders clickable reward card widgets.
   - Once a reward is redeemed and deleted from the database catalog, the corresponding card widget is automatically and dynamically hidden from the chat feed.

3. **Conversational Guardrails**:
   - The AI reasoner has strict system instructions to only discuss and handle Kobie rewards, points, or loyalty tier options.
   - Any unrelated topics (such as general knowledge, coding, politics) are politely redirected back to their loyalty profile details.

4. **Fuzzy Search & Intent Synonym Mapping**:
   - Search-synonym intents (such as `"list rewards"`, `"vouchers"`, `"available"`, etc.) are dynamically normalized to the `"search"` intent.
   - Generic searches (e.g. `"available rewards"`) are intercepted to prevent literal keyword filtering, successfully returning all currently available vouchers.

5. **Security Gates (Idempotency & Rate Limiting)**:
   - Built-in idempotency ledgers block duplicate voucher issuance from double-clicking.
   - Rate limiters prevent rapid submission abuse (max 1 transaction per 3 seconds per user).

---

## Tech Stack

* **Backend**: FastAPI (Python), Uvicorn, Pydantic, Supabase client
* **Frontend**: React (Vite, JS), Lucide Icons, Canvas Confetti
* **AI Models**: Anthropic Claude 3.5 Sonnet (Reasoner), Groq Llama 3.1 8B (Intent Router)
* **Database**: PostgreSQL (via Supabase) / Local Mock Database fallback

---

## Project Structure

```text
├── backend/
│   ├── main.py          # FastAPI application server & routes
│   ├── agent.py         # AI intent routing & local simulation reasoning graph
│   ├── tools.py         # Core business logic tools (search, check, redeem, earn path)
│   ├── database.py      # Database proxy connectors (Supabase & Local Fallback)
│   ├── config.py        # Environment variables loader
│   ├── schema.sql       # Database table definitions
│   ├── test_backend.py  # Unit, security, and integration test suite
│   ├── requirements.txt # Python dependencies list
│   └── venv/            # Python virtual environment (ignored)
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx      # Main application state and graph orchestrator
│   │   └── components/  # UserProfileSidebar, ChatInterface, ArchitectureVisualizer, Login
│   ├── package.json     # Node dependencies list
│   └── index.html       # Vite HTML entry point
│
└── README.md            # This file
```

---

## Getting Started

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. Install python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the `backend/` folder and populate it:
   ```env
   PORT=8000
   HOST=127.0.0.1
   GROQ_API_KEY=your_groq_api_key
   ANTHROPIC_API_KEY=your_anthropic_api_key
   SUPABASE_URL=your_supabase_url
   SUPABASE_KEY=your_supabase_key
   ```
   *(Note: If API keys or Supabase configurations are omitted, the server will automatically fall back to the offline high-fidelity local simulator and mock in-memory database).*

5. Start the FastAPI server:
   ```bash
   python main.py
   ```
   The backend will run on `http://localhost:8000`.

---

### 2. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd ../frontend
   ```

2. Install node dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The frontend will run on `http://localhost:5173`.

---

## Running Automated Tests

To verify backend tool security and database isolation integrity, run the test suite:

```bash
cd backend
# Make sure virtual environment is active
python test_backend.py
```
