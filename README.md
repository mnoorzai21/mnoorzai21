# Hi, I'm Mohammad Nabi Noorzai 👋

Software engineer and **Computer Science graduate from San Diego State University (December 2024)**. I build full-stack web applications with React, Next.js, TypeScript, Node.js, and Python, and I'm especially interested in fintech and real-time data.

🎯 **Open to Software Engineer, Frontend Developer, and Full-Stack Developer roles**, remote preferred, also open to San Diego.

## Featured Projects

### 📈 [Stock Scanner](https://github.com/mnoorzai21/stock-scanner) · [Live Demo](https://mnoorzai21.github.io/stock-scanner/)
A real-time momentum scanner that runs live every trading day: it follows a real-time news stream, checks thousands of U.S. stocks every minute against five trading filters (price, % gain, relative volume, share float, and fresh news), and sends alerts to my phone within seconds.
- **React, Vite, Node.js, Express**, WebSockets, Alpaca, Massive, and Finnhub APIs, Telegram Bot API
- Early Mover alerts catch stocks up 5%+ in 5 minutes that already meet 3 of 5 filters; an explain endpoint shows which filters a stock passes
- News stream with automatic reconnect and a backup news source; 76 automated tests with Node's test runner; CI and deployment through GitHub Actions, GitHub Pages, and Render

### 📊 [TradeLens](https://github.com/mnoorzai21/tradelens) · [Live Demo](https://tradelens-mnoorzai.vercel.app)
A full-stack trading journal where day traders log their trades and see what actually makes money: P/L, win rate, expectancy, R-multiples, and max drawdown.
- **Next.js, TypeScript, PostgreSQL (Neon), Prisma**, Better Auth, Zod, Tailwind CSS
- Server Components and Server Actions with server-side validation; every query scoped to the signed-in user (IDOR-safe)
- Exact decimal money math covered by Vitest unit tests; CI on GitHub Actions and preview deployments on Vercel for every pull request

### ⚡ [Day Trading Dashboard](https://github.com/mnoorzai21/day-trading-dashboard) · [Live Demo](https://day-trading-dashboard-three.vercel.app/)
A real-time dashboard for small-cap momentum trading: it scans about 5,800 U.S. stocks every 30 seconds, streams a live watchlist, and shows charts, Level 2, time and sales, and catalyst-tagged news in one place. The live demo runs in the browser with simulated data, no login needed.
- **Python, FastAPI, React, TypeScript**, WebSockets, Schwab Trader API, TradingView Lightweight Charts, SQLite
- One shared market-data stream fanned out to every client, exact decimal prices, and alerts that fire once per stock per day
- About 589 automated tests (pytest and Vitest), CI on GitHub Actions, and a Tauri desktop app that keeps API keys in the system credential store

### 📚 [Book Search](https://github.com/mnoorzai21/book-searchjet-mnn) · [Live Demo](https://mnoorzai21.github.io/book-searchjet-mnn/)
Search the Google Books catalog, create an account, and keep a personal reading list.
- **React, Vite, Apollo GraphQL, Express, MongoDB Atlas**, JWT authentication
- Server-side Google Books search with caching; API tests against an in-memory MongoDB, CI on GitHub Actions; frontend on GitHub Pages, API on Render

### 💼 [Developer Portfolio](https://github.com/mnoorzai21/nabi-portfolio) · [Live Site](https://mnoorzai.vercel.app)
My personal portfolio, showcasing my projects, skills, and resume.
- **Next.js (App Router), TypeScript, Tailwind CSS**, mostly Server Components for fast, static pages
- Accessible, responsive design with Playwright end-to-end tests and a generated Open Graph preview image; deployed on Vercel

### 🌤️ [Weather Dashboard](https://github.com/mnoorzai21/weather-dashboard-mnn) · [Live Demo](https://mnoorzai21.github.io/weather-dashboard-mnn/)
Search any city for current conditions and a five-day forecast, with saved search history.
- **JavaScript, Express**, OpenWeatherMap API, responsive layout

## Tech Stack

- **Languages:** TypeScript, JavaScript, Python, Java, C/C++, SQL, HTML, CSS
- **Frontend:** React, Next.js, Vite, Tailwind CSS, Bootstrap, Apollo Client
- **Backend:** Node.js, Express, FastAPI, REST APIs, WebSockets, GraphQL (Apollo Server), Next.js Server Actions
- **Databases:** PostgreSQL, MySQL, MongoDB, SQLite, Prisma ORM
- **Auth & Validation:** Better Auth, JWT, Zod, pydantic
- **Testing:** Vitest, Playwright, pytest, Node test runner
- **Tools:** Git, GitHub Actions, Vercel, Neon, Render, GitHub Pages, Tauri, VS Code, npm

## Connect

- 💼 [LinkedIn](https://www.linkedin.com/in/mnoorzai21)
- 📫 [mnoorzai21@gmail.com](mailto:mnoorzai21@gmail.com)
- 🌐 [Portfolio](https://mnoorzai.vercel.app)