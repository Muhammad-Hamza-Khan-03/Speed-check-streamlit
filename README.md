# Internet Speed Test App in Python with Streamlit, speedtest-cli and Plotly

A small Streamlit web app that measures download and upload speed with the `speedtest-cli` library and shows the results on Plotly gauges and a history chart. You can let it pick the nearest Speedtest.net server or choose one yourself. It also shows your public IP, ISP and approximate location. I built it to learn how speed tests work and how to deploy a Streamlit app.

**Live app:** [speed-check-app.streamlit.app](https://speed-check-app.streamlit.app/app) · **Demo video:** [Google Drive](https://drive.google.com/file/d/1eBSJaqnC_z_m7CVw1JqQBQSmFA-1siBO/view?usp=drive_link)

**Topics:** Python, Streamlit, speedtest-cli, Plotly, gauge charts, network speed test, download and upload speed, Streamlit multipage app, Streamlit session state, Streamlit Community Cloud, ipify, IP geolocation, Dev Containers.

![Speed check app screenshot](Screenshot%20from%202025-09-30%2012-40-30.png)

## What it does

- Measures download and upload speed in Mbps.
- Picks the best server automatically, or lets you choose one from the sidebar.
- Shows each result on a Plotly gauge and keeps a history chart for the session.
- Shows your public IP, local IP, city, region, country and ISP.

## How it works

```mermaid
flowchart LR
    U[Browser] --> ST[Streamlit server<br/>streamlit_app.py]
    ST --> H[pages/home.py<br/>landing page]
    H -->|Go to Speed Test| A[pages/app.py]
    A --> IP[ipify + ip-api.com<br/>IP and location]
    A --> SV[speedtest-cli<br/>server list / best server]
    SV --> T[download, upload]
    T --> SS[st.session_state<br/>history lists]
    SS --> P[Plotly gauges<br/>+ history chart]
```

1. `speedtest.Speedtest()` loads the Speedtest.net server list.
2. `get_best_server()` pings nearby servers and keeps the fastest. In manual mode the chosen server is passed in instead.
3. `download()` and `upload()` return bits per second; the app divides by 1,000,000 to get Mbps.
4. Each run appends to lists in `st.session_state`, so the history survives Streamlit's reruns.

## Important: where the test runs

`speedtest-cli` runs on the machine that runs the Python code. Run locally, it measures your connection. **On Streamlit Community Cloud it measures the cloud server's connection, not the visitor's**, and the IP and location shown are the server's too. Browser-based speed tests avoid this by downloading and uploading test data from JavaScript in the visitor's browser. Keep this in mind for any server-side network tool.

## Run locally

Requirements: Python 3.9 or later.

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/speed-check-streamlit.git
cd speed-check-streamlit
pip install -r requirements.txt
streamlit run streamlit_app.py
```

The repo also has a `.devcontainer` for GitHub Codespaces and VS Code Dev Containers.

A full test takes from a few seconds to about two minutes, depending on the server and your connection.

## Known issues

- **"Number of Times" does not stop after N runs.** `update_charts()` loops `while st.session_state.is_running`, and nothing inside the loop sets it to `False`, so tests repeat until you press Stop. Fix: run a plain `for` loop over the count and drop the inner `while`.
- The location lookup uses `http://ip-api.com` (plain HTTP; the free tier does not offer HTTPS).
- Ping is measured and stored in session state but not shown yet.
- `__pycache__` folders are committed; add them to `.gitignore`.

## Project layout

```text
streamlit_app.py       Entry point; renders the home page
pages/home.py          Landing page with a button to the test
pages/app.py           Speed test, IP lookup, gauges and history
requirements.txt       streamlit, speedtest-cli, plotly
.devcontainer/         Codespaces / Dev Container setup
```

## What this project shows

- Python web app development and deployment with Streamlit.
- Data visualisation with Plotly.
- Working with network APIs and third-party Python libraries.
- Understanding of client-side versus server-side execution.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
