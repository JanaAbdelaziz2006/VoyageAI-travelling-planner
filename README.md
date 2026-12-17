

# VoyageAI Hybrid Travel Planner 🌍✈️

**VoyageAI** is a robust, intelligent, and flexible hybrid travel planning backend and web application built with **FastAPI**, **SerpApi**, and optional **Google Gemini AI**. It automatically searches real-time hotel listings, local attractions, top-rated restaurants, transport operators, and transit routes to generate comprehensive, data-driven, and customizable itineraries.

---

## 🚀 Key Features

- **Hybrid Architecture:** Combines live data extraction via SerpApi (Google Hotels, Google Maps, Google Search, Google Maps Directions) with optional Gemini LLM intelligence for explanation and multi-lingual translation.
- **Smart Ranking Algorithms:** Advanced scoring system for hotels, restaurants, and transport options factoring in user ratings, review counts, pricing, distance, and requested amenities (e.g., pool, spa, beach).
- **Automated Itinerary Scheduling:** Automatically builds day-by-day travel schedules pairing top tourist attractions with premier local dining spots across the trip duration.
- **Door-to-Door Transfer Planning:** Calculates transit routes and summaries between transport terminals (bus stations, airports, train stations) and selected hotels using Google Maps Directions.
- **Strict Data Integrity & Guardrails:** Designed to prevent hallucination — if data or pricing is unavailable, it reports it transparently rather than inventing values.
- **Modern Web Frontend:** Clean, responsive UI with interactive forms and dynamic itinerary rendering.

---

## 🛠️ Project Structure

```text
voyageai_replacement-main/
│
├── main.py                # FastAPI application entry point & API endpoints
├── ai_engine.py           # Hybrid orchestration & optional Gemini explanation layer
├── search_engine.py       # SerpApi wrapper with local caching and error handling
├── ranking.py             # Algorithmic ranking for hotels, restaurants, & transport
├── requirements.txt       # Python package dependencies
├── .env.example           # Environment variables template
├── templates/
│   └── index.html         # Frontend user interface
└── static/
    ├── css/
    │   └── style.css      # Custom styling
    └── js/
        └── app.js         # Frontend interaction logic
```

---

## ⚙️ Installation & Setup

### 1. Prerequisites
- Python 3.10+ installed on your system.
- A valid [SerpApi](https://serpapi.com/) API key.
- (Optional) A Google Gemini API key if you want AI-generated explanations and translations.

### 2. Clone or Extract the Repository
Navigate to the project directory:
```bash
cd voyageai_replacement-main
```

### 3. Create a Virtual Environment & Install Dependencies
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the root directory (or copy from `.env.example`):
```env
SERPAPI_KEY=your_serpapi_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.6-flash
SERPAPI_HL=en
SERPAPI_GL=tr
SERPAPI_CURRENCY=TRY
```

---

## 🏃‍♂️ Running the Application

Start the FastAPI development server using Uvicorn:
```bash
python main.py
```
*Alternatively:*
```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open your web browser and navigate to:
👉 **http://127.0.0.1:8000**

---

## 🔌 API Endpoints

### `GET /`
Serves the interactive frontend web application.

### `GET /api/health`
Returns system status, API configuration status (SerpApi & Gemini), and active model information.

### `POST /api/plan-trip`
Generates a comprehensive trip plan based on user criteria.

#### Request Body Example (`application/json`):
```json
{
  "origin": "Bursa",
  "destination": "Istanbul",
  "start_date": "2026-09-15",
  "nights": 3,
  "adults_count": 2,
  "children_count": 0,
  "rooms_count": 1,
  "transport_mode": "Bus",
  "budget_type": "cheapest_best",
  "hotel_min_rating": 8.0,
  "amenities": ["spa", "pool"],
  "meal_board": "breakfast_only",
  "language": "en"
}
```



## 📦 Caching Mechanism
To optimize API usage and reduce latency, `search_engine.py` implements a robust file-based caching system (`.cache/`) with SHA-256 hashed request parameters and configurable Time-To-Live (TTL) durations.

---

## 🛡️ License
Distributed under the MIT License. See `LICENSE` for more information.


---




## Photos of the Website's interface 🌍✈️:

<img width="1918" height="837" alt="image" src="https://github.com/user-attachments/assets/f92a64d0-7161-4dc6-8916-f9107536930a" />
<img width="1920" height="838" alt="image" src="https://github.com/user-attachments/assets/9e42e26b-bf42-460b-b844-e32c9b1f8f40" />
<img width="1920" height="838" alt="image" src="https://github.com/user-attachments/assets/3eab7c13-da36-4ac1-8411-3c3f9d8b01d8" />
<img width="1920" height="842" alt="image" src="https://github.com/user-attachments/assets/33dd3f00-0eed-4cae-baa1-193240bcef22" />
<img width="1919" height="825" alt="image" src="https://github.com/user-attachments/assets/5e5f4efd-3167-4a30-9ad9-577e631715ac" />
<img width="1892" height="831" alt="image" src="https://github.com/user-attachments/assets/a390bcdf-d7d0-4cd8-879a-3998c62e1d9c" />
<img width="1920" height="812" alt="image" src="https://github.com/user-attachments/assets/7028220d-9532-4f1a-a76d-2c4b975b7ef9" />
<img width="1920" height="813" alt="image" src="https://github.com/user-attachments/assets/63ca151b-a71a-4973-9a61-8c8b0d4a7d54" />
<img width="1920" height="836" alt="image" src="https://github.com/user-attachments/assets/fde6d235-d703-40d9-abf5-36a45001a8af" />
<img width="1920" height="826" alt="readme 1" src="https://github.com/user-attachments/assets/6506720d-b277-4750-80cc-565c2b2d2c06" />
<img width="1919" height="828" alt="readme 2" src="https://github.com/user-attachments/assets/6dea9561-aaec-43ec-874b-c59df0f74248" />
<img width="1885" height="828" alt="readme 3" src="https://github.com/user-attachments/assets/7c2343bd-8763-4f81-9c82-afdcf7b65718" />
<img width="1915" height="809" alt="readme 4" src="https://github.com/user-attachments/assets/b0df1a8e-8e0d-4aad-98e7-12ef55cb375a" />
<img width="1920" height="815" alt="readme 5" src="https://github.com/user-attachments/assets/21389590-86c3-4045-8a3a-ebe7cb376bb7" />
<img width="1920" height="819" alt="readme 6" src="https://github.com/user-attachments/assets/03cb90e1-541f-4790-8034-0ef8b8184ccb" />
<img width="1920" height="825" alt="readme 7" src="https://github.com/user-attachments/assets/4656b8d5-b5ec-436f-b834-fb0a9be1acf2" />
<img width="1920" height="822" alt="readme 8" src="https://github.com/user-attachments/assets/84bb61b5-0090-417e-b260-32e591804023" />
<img width="1920" height="825" alt="readme 9" src="https://github.com/user-attachments/assets/bebb4bdd-d8d6-41f5-a34e-eac75370836c" />
<img width="1920" height="824" alt="readme 10" src="https://github.com/user-attachments/assets/132df002-78cf-4c9c-8025-bebdf997490a" />
<img width="1920" height="831" alt="readme 11" src="https://github.com/user-attachments/assets/4998f49f-98e3-42ba-ba28-665fc01d8e9b" />
<img width="1920" height="833" alt="readme 12" src="https://github.com/user-attachments/assets/d71a682b-9cae-465e-96ff-65714dcc883b" />
<img width="1920" height="834" alt="readme 13" src="https://github.com/user-attachments/assets/1d2454e6-97de-4378-ae04-50e30fa4201b" />
<img width="1920" height="838" alt="readme 14" src="https://github.com/user-attachments/assets/696983a4-135c-44ad-bc15-d6c154f76abb" />
<img width="1920" height="838" alt="readme 15" src="https://github.com/user-attachments/assets/c4256b7c-d8a6-48ac-8a9d-b473e6b19f8d" />
<img width="1920" height="829" alt="readme 16" src="https://github.com/user-attachments/assets/1913129f-e1eb-4485-8647-1bb7b5dbcaa7" />
<img width="1920" height="836" alt="readme 17" src="https://github.com/user-attachments/assets/a1b528cb-f54e-4cfc-8e29-750c8c4dda2b" />
<img width="1920" height="804" alt="readme 18" src="https://github.com/user-attachments/assets/1b52b35a-f6dc-424b-8366-357d1eb74eeb" />
<img width="1920" height="836" alt="readme 19" src="https://github.com/user-attachments/assets/bbc53f26-2fb7-42bc-a0c3-b3051928fc08" />
<img width="1920" height="828" alt="readme 20" src="https://github.com/user-attachments/assets/9b529966-76e7-4546-9aec-c6178bc2d335" />
<img width="1918" height="834" alt="readme 21" src="https://github.com/user-attachments/assets/950aca56-f001-4795-b0c6-c14a3335ebb6" />
<img width="1920" height="835" alt="readme 22" src="https://github.com/user-attachments/assets/a190fdb5-f6ab-487e-a58f-076aa7ff555a" />

