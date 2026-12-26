<img src="assets/header.svg" alt="Vishal Pasumarty — applied ML, healthcare diagnostics, compute infrastructure" width="100%">

I build machine-learning systems and then try hard to break them. Most of what I've
learned came from the second half.

Third-year CS (Data Science) at VNR VJIET. Software development intern at **C-DAC Hyderabad**,
building offline RAG pipelines. Previously shipped camera-based food recognition at **Kalories**.

**[Email](mailto:vishalpasumarty@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/vishal-pasumarty-55a245334/)**

---

### Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/InrVishal/rag-local"><img src="assets/rag-local.svg" alt="rag-local" width="100%"></a>

Chat with your documents, fully offline. Answers cite their source, and nothing leaves the machine.

`FastAPI` `Ollama` `ChromaDB`

</td>
<td width="50%" valign="top">
<a href="https://github.com/InrVishal/nightshift"><img src="assets/nightshift.svg" alt="nightshift" width="100%"></a>

Idle GPUs pooled into a compute network. Price and deadline quoted before the job runs. **[Live site](https://nightshift-ten-iota.vercel.app)**

`Next.js` `Drizzle` `Postgres`

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/InrVishal/agroweather-panchayat"><img src="assets/agroweather-panchayat.svg" alt="agroweather-panchayat" width="100%"></a>

Can a global forecast be sharpened to village level? I tested it before building on it. The story is below.

`ECMWF IFS` `NOAA GFS` `GRIB`

</td>
<td width="50%" valign="top">
<a href="https://github.com/InrVishal/hemoscan-ai"><img src="assets/hemoscan-ai.svg" alt="hemoscan-ai" width="100%"></a>

Anemia severity from eight CBC parameters, with a clinical dashboard. 90.2% held-out accuracy, measured on synthetic data.

`scikit-learn` `Flask` `React`

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/InrVishal/deepgen-enhancer"><img src="assets/deepgen-enhancer.svg" alt="deepgen-enhancer" width="100%"></a>

CNN + BiLSTM over 20,468 DNA sequences. Inference rewritten in NumPy so it deploys without PyTorch. **[Live site](https://sangameshwarsir.vercel.app)**

`PyTorch` `NumPy`

</td>
<td width="50%" valign="top">
<a href="https://github.com/InrVishal/internsetu"><img src="assets/internsetu.svg" alt="internsetu" width="100%"></a>

Internship matching where the fairness boost is reported separately from the merit score. **[Live site](https://equitable-internship-hub.vercel.app)**

`React` `TypeScript` `Gemini`

</td>
</tr>
</table>

---

### The one I'd actually talk about

**[agroweather-panchayat](https://github.com/InrVishal/agroweather-panchayat)** doesn't work, and that's the result.

The plan was village-resolution rainfall forecasts for farm advisories, downscaled from
global models. Before shipping it I ran an information-value gate: does the downscaled
forecast beat the raw model on held-out data?

```
Raw ECMWF error, day 1    8.045 mm/day
Error cut by downscaling  −2.94% (worse)
Calibration gain          +0.278 nats/obs
```

Correcting each village from its own past errors made the forecast worse,
not better: the within-cell error doesn't carry the forecast signal, so a
better 0.25 degree model can't add static village-level skill. The one real
gain was in uncertainty. Spread varies about ninefold with rainfall
intensity, and modelling that improved calibration — better at knowing
how unsure to be, no better at predicting the rain. The repo says so
instead of shipping a forecast a farmer might plant on.

<img src="assets/spread.svg" alt="Chart: the spread between rain gauges inside one forecast cell grows from ±2.0 mm on the driest forecasts to ±18.2 mm on the wettest. A single fixed spread would assume ±9.8 mm everywhere." width="100%">

---

### Read the number, then the small print

| Project | The number | The small print |
|:--|:--|:--|
| **[hemoscan-ai](https://github.com/InrVishal/hemoscan-ai)** | 90.2% held-out accuracy | Measured on synthetic data. The first draft said 98%. |
| **[revora](https://github.com/InrVishal/revora)** | 93.28% held-out accuracy | Always guessing "low risk" gets 61.7%. The patients are synthetic, and formulas in the repo set their labels. |
| **[agroweather-panchayat](https://github.com/InrVishal/agroweather-panchayat)** | −2.94% | Real rain gauges, real forecasts, and a negative result. |

---

<details>
<summary><b>Stack</b></summary>

<br>

- **Languages** · Python, Java, C, TypeScript, JavaScript, SQL
- **ML** · PyTorch, scikit-learn, CNN, BiLSTM, RAG, NumPy, Pandas, OpenCV
- **Systems** · FastAPI, Flask, Next.js, React, Postgres, MongoDB, Docker
- **Learning now** · vector search internals, distributed scheduling

</details>

<details>
<summary><b>Away from the terminal</b></summary>

<br>

- **First place** · Life Sciences & Healthcare, international startup pitch competition
- **First place** · CEO Summit, IIT Hyderabad
- **Second place** · startup pitching, BITS Hyderabad
- **Campus** · ISTE and EDCell at VNR VJIET: workshops, ideathons, pitch events
- **Languages** · English, Telugu, Hindi

</details>

---

**[vishalpasumarty@gmail.com](mailto:vishalpasumarty@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/vishal-pasumarty-55a245334/)**

<sub>If a README here claims a number, the repo contains the code that produced it.</sub>
