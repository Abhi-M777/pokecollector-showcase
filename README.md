# pokecollector-showcase

PokeCollector

Scan a Pokémon card, know what it's worth, and know whether it's worth grading.

PokeCollector is a mobile app for Pokémon TCG collectors. Point your phone at a card and it identifies the exact printing, pulls current market prices, and tracks your collection and master sets. Its main feature is a condition check: scan the front and back of a card and the app measures centering, corners, edges and surface against PSA's grading standards, estimates a grade, and tells you whether grading would make or lose you money.

🚧 Work in progress. Built in phases; see Roadmap for what's done and what's next.

<!-- Add screenshots here: scan result, grade result, collection, master set, trade checker -->
Why

Popular collection apps mark every scanned card "Near Mint," which hides what a specific copy is actually worth. PokeCollector measures the real card instead, focuses only on Pokémon, and supports English and Japanese cards from day one.

Features

Scanning and identification

Camera scan with a card-shaped guide; the photo is flattened to a straight-on image
Identifies the exact card by reading the collector number and set code from the card's corners, confirmed with an image match against 37,000+ cards
English and Japanese cards, with automatic language detection
Variant selection (normal, reverse holo, holo, 1st edition) with variant-specific prices
Clear "couldn't identify" fallback with manual search instead of wrong guesses

Collection and master sets

Collection with portfolio value, card detail pages, and bulk editing
Master set tracking: owned vs. missing, standard vs. master set mode, and cost to complete

Grading (condition check)

Guided front and back capture, with photo-quality checks (tilt, glare, blur)
Centering ratios for front and back, judged against PSA limits (e.g. PSA 10: front about 55/45 to 60/40, back 75/25 or better)
Corners and edges: detects whitening, chipping, rounding and nicks
Surface: flags creases and stains (partial check)
Overall estimated grade, capped by the weakest area, with a "Limited by" explanation
Should I grade this? Compares graded value minus fees and shipping across PSA, CGC and BGS

Trading

Trade checker with both sides' values, cash on either side, and a fair/ahead/behind verdict
Condition-aware prices and an optional dealer percentage

Accounts

Email sign-in with per-user data protected by Row Level Security
How identification works
Flatten. Find the card's four corners with OpenCV and warp to a 630×880 image.
Read the corners. PaddleOCR reads the collector number (e.g. 130/196) and set code (e.g. SV11B) from small crops of the bottom corners.
Detect language. Settled from the corner reads when possible; only reads the name strip when unclear.
Match. Candidates are filtered and boosted by number and set code, then confirmed with a CLIP image embedding (nearest-neighbor search in Postgres/pgvector).
Decide. High confidence → one result; low confidence → top 3 choices; no match → "couldn't identify" plus search.

Performance: identification went from about 20 s to about 2 s per scan by limiting OCR to small regions, settling language from data already read, using lighter OCR models where accuracy held, and moving embedding search into the database, with no loss in accuracy on the eval set.

Tech stack
Layer	Tech
Mobile app	Expo (React Native), TypeScript
Backend	Python, FastAPI
Computer vision	OpenCV (flattening, centering, corners/edges/surface)
OCR	PaddleOCR
Image matching	CLIP (open_clip ViT-B/32) + pgvector
Database and auth	Supabase (Postgres, Auth, Storage, Row Level Security)
Card data and prices	TCGdex, PkmnPrices
Deployment	Docker (host: Railway, planned)
CI	GitHub Actions (in progress)
Project structure
PokeCollector/
├── app/        # Expo mobile app
├── backend/    # FastAPI server, CV pipeline, scripts, tests
│   ├── app/        # API code
│   ├── config/     # PSA limits, grading fees, plan limits
│   ├── scripts/    # setup, migrations, timing, cleanup
│   └── tests/
├── PRODUCT_SPEC.md
└── AGENTS.md   # project context for AI coding assistants
Running locally

Requirements: Python 3.11+, Node.js, Expo Go on your phone, a Supabase project, and API keys for the price sources.

bash
# Backend
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # fill in DATABASE_URL, SUPABASE_URL, API keys
uvicorn app.main:app --host 0.0.0.0 --port 8000

# App (in another terminal)
cd app
npm install
cp .env.example .env.local    # fill in EXPO_PUBLIC_* values
npx expo start                # scan the QR code with Expo Go

Your phone and computer need to be on the same Wi-Fi when running locally.

Testing
bash
cd backend
.venv/bin/pytest                           # backend tests
.venv/bin/python scripts/time_identify.py  # identification speed and accuracy

The identification eval runs on labeled photos of real cards and must pass after every change to the matching pipeline.

Roadmap
[x] Scan, identify, price, and save cards (English and Japanese)
[x] Master set tracking with cost to complete
[x] Card detail pages
[x] Condition check: centering, corners, edges, surface, overall grade
[x] Should-I-grade calculator
[x] Trade checker with cash and dealer percentages
[x] Accounts, Supabase migration, Row Level Security
[x] Identification speed: about 20 s → 2 s
[ ] CI on GitHub Actions
[ ] Backend deployment
[ ] Free/Pro subscriptions
[ ] Social: profiles, friends, wishlists, trade proposals, shareable results
[ ] Live camera feedback and auto-capture
[ ] App Store / Play Store release
Disclaimer

Grade estimates are estimates only and are not a guarantee of any grade from PSA, CGC, BGS or any other grading company.

Pokémon and all related names and images are trademarks of Nintendo, Creatures Inc., GAME FREAK inc. and The Pokémon Company. This project is not affiliated with, endorsed by, or sponsored by any of them, or by any grading company.

Author

Abhinav Mummidi · GitHub
