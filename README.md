# GenWebly

Describe a website in plain words and get a page you can preview, revise and download. Built with Python, Streamlit and the Gemini API.

**Live demo:** https://genwebly-v1.streamlit.app (it sleeps when unused, so press the wake-up button and wait a moment)

## What it does

- Turns a text prompt into a full web page with Gemini
- Picks a colour theme that suits the topic, such as a cafe, a wedding or a startup
- Lets you choose the stack and add your own background image
- Previews the page and shows its source code
- Takes notes and regenerates the page with your changes
- Cleans the generated HTML before showing it

## Run it

You need Python 3 and a Gemini API key.

```bash
git clone https://github.com/Adhi1106/GenWebly.git
cd GenWebly
pip install -r requirements.txt
echo "GEMINI_API_KEY=your_key_here" > .env
streamlit run app.py
```

`.env` is ignored by Git, so your key stays on your computer.

## What I learned

- Building and deploying a Streamlit app
- Calling an AI API and handling its errors
- Checking and cleaning model output before showing it to a user
