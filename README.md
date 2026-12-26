# Flask API for a trained machine learning model

My first try at putting a trained model behind a web form.

- **`app.py`** loads a pickled model, reads the numbers from a form, and shows the prediction.
- **`calculator.js`, `calculator.css`** are a separate exercise: a calculator with a small state machine for the last operator.

```python
features = [np.array([float(x) for x in request.form.values()])]
prediction = model.predict(features)
```

**Status:** the HTML files are not in this repo, so the app starts but has no page to show. Add `templates/index.html` with a form that posts to `/predict`.

Only load pickle files you trust. They can run code.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
