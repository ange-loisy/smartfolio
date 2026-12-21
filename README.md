# smartfolio

Smartfolio is a SaaS that automates the creation of personalized digital CVs for developers and computer science students. This open-source repository contains the original web front end and a minimal Flask backend that lets you browse the interface without connecting the proprietary services.

![preview of the landing page](templates/portfolio_landing.png)


## Contents

- Full front end (HTML, CSS, JS templates) from the original application.
- Reduced Flask backend (`main.py`) with dummy responses so the user flows still work.
- Two screenshots (`templates/portfolio_landing.png` and `templates/portfolio_example.png`) show the home page and an example of the generated product.
- TikTok: [@smartfolio.ai](https://www.tiktok.com/@smartfolio.ai)

## Example of a custom-generated portfolio
![example of a custom-generated portfolio](templates/portfolio_example.png)


## Quick start

```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
set STATIC_WEBSITE_PASSWORD=demo  # optional: change the demo password
python main.py
```

Then open http://localhost:5000 in your browser and log in with any company name and the password you set (`demo` by default).

## Customization

- `STATIC_WEBSITE_PASSWORD` sets a simple password for the deployed version.
- `STATIC_WEBSITE_SECRET` lets you set a custom Flask secret key (otherwise the default value `change-me` is used).
- Assets are in `static/` and templates are in `templates/`.

The AI integrations and automations were removed to avoid any leak of keys or sensitive data. You can reconnect your own services by adding your endpoints in `main.py`.

## Project status

The platform is no longer hosted, but the online presence continues through TikTok (@smartfolio.ai). This repository serves as a reference for any relaunch or future reuse.
