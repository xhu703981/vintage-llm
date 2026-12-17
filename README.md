# Vintage LLM Demo

Live demo: https://xhu703981.github.io/vintage-llm/

A static GitHub Pages demo of **Vintage LLM**, a 359.8M-parameter language model trained from scratch on 8.4B tokens from 40,629 public-domain books published in 1940 or earlier. The page is a single `index.html` with inline CSS/JS; it calls the model backend (FastAPI, contrastive search with sentence-end stopping) running on [Akash Network](https://akash.network).

- Model weights and server code: https://huggingface.co/RobinHU73/vintage-llm-350m
- Training code: https://github.com/xhu703981/Pre-Internet-LLM-

## Changing the backend URL

The Akash URL changes on every redeploy. Edit the `API_BASE` constant near the top of the `<script>` block in `index.html` and commit to `main`; GitHub Pages redeploys automatically. To test another backend without editing, open the page with `?api=https://other-backend`.

If the backend is closed (it is shut down when idle to save cost), the page shows that the demo backend is paused.
