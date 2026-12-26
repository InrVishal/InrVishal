<img src="assets/header.svg" alt="Vishal Pasumarty — applied ML, healthcare diagnostics, compute infrastructure" width="100%">

I build machine-learning systems and then try hard to break them. Most of what I've
learned came from the second half.

Third-year CS (Data Science) at VNR VJIET. Software development intern at **C-DAC Hyderabad**,
building offline RAG pipelines. Previously shipped camera-based food recognition at **Kalories**.

---

### Selected work

| | | |
|:--|:--|:--|
| **[rag-local](https://github.com/InrVishal/rag-local)** | Chat with your documents, fully offline. Nothing leaves the machine. | `FastAPI` `Ollama` `ChromaDB` |
| **[nightshift](https://github.com/InrVishal/nightshift)** · [live](https://nightshift-ten-iota.vercel.app) | Idle GPUs pooled into a compute network. Price and deadline quoted before the job runs. | `Next.js` `Drizzle` `Postgres` |
| **[agroweather-panchayat](https://github.com/InrVishal/agroweather-panchayat)** | Village-level rainfall forecasting. See below. | `ECMWF IFS` `NOAA GFS` `GRIB` |
| **[hemoscan-ai](https://github.com/InrVishal/hemoscan-ai)** | Anemia severity from eight CBC parameters, with a clinical dashboard. | `scikit-learn` `Flask` `React` |
| **[deepgen-enhancer](https://github.com/InrVishal/deepgen-enhancer)** | CNN + BiLSTM over 20,468 DNA sequences. Inference rewritten in NumPy so it deploys without PyTorch. | `PyTorch` `NumPy` |
| **[internsetu](https://github.com/InrVishal/internsetu)** | Internship matching where the fairness boost is reported separately from the merit score. | `React` `TypeScript` `Gemini` |

---

### The one I'd actually talk about

**agroweather-panchayat** doesn't work, and that's the result.

The plan was village-resolution rainfall forecasts for farm advisories, downscaled from
global models. Before shipping it I ran an information-value gate — does the downscaled
forecast beat the raw model on held-out data?

```
ECMWF, lead day 1      MAE  8.045 mm/day
Out-of-sample R²            −2.94%
Held-out NLL           +0.278 nats/obs
```

Negative R² means the downscaling was worse than predicting the mean. A positive NLL gap
means it was confidently wrong, which is the dangerous kind. So the repo documents the
failure instead of shipping a forecast a farmer might plant on.

Everything else here has a number attached, and every number was measured rather than
claimed. `hemoscan-ai` reads 90.2% on held-out data, not the 98% the first draft said.
`revora` reads 93.28% — against a 61.7% majority-class baseline, on synthetic patients
whose labels come from formulas in the repo, which is a fact the README states plainly.

---

<details>
<summary><b>Stack</b></summary>

<br>

**Languages** · Python, Java, C, TypeScript, JavaScript, SQL
**ML** · PyTorch, scikit-learn, CNN, BiLSTM, RAG, NumPy, Pandas, OpenCV
**Systems** · FastAPI, Flask, Next.js, React, Postgres, MongoDB, Docker
**Learning now** · vector search internals, distributed scheduling

</details>

<details>
<summary><b>Stats</b></summary>

<br>

<img height="150" src="https://github-readme-stats.vercel.app/api?username=InrVishal&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=e8a33d&icon_color=e8a33d" />
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=InrVishal&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=e8a33d&langs_count=8" />

</details>

<details>
<summary><b>Away from the terminal</b></summary>

<br>

ISTE and EDCell at VNR VJIET — workshops, ideathons, pitch events.
First place, Life Sciences & Healthcare, international startup pitch competition.
First place, CEO Summit, IIT Hyderabad. Second, startup pitching, BITS Hyderabad.
English, Telugu, Hindi.

</details>

---

**[vishalpasumarty@gmail.com](mailto:vishalpasumarty@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/vishal-pasumarty-55a245334/)**

<sub>If a README here claims a number, the repo contains the code that produced it.</sub>
