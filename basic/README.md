Quick start

This project must be served over HTTP (not opened with `file://`) because ES modules and import maps require a proper origin.

Options:

- Python 3 (built-in):

```bash
cd basic
python -m http.server 8000
# Then open http://localhost:8000 in your browser
```

- Node (http-server):

```bash
npm install -g http-server
cd basic
http-server -c-1
# open the printed URL (usually http://localhost:8080)
```

- VS Code: Install the "Live Server" extension and click "Go Live" while the `basic` folder is open.

After serving, open the site in your browser and the example should run. If you still see errors, run the devtools console and share the messages.