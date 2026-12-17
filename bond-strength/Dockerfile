FROM python:3.13-slim

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app

# The extra index holds the CPU-only PyTorch builds, which keeps the image far smaller than the
# default build with GPU libraries.
# Chemprop pulls in aimsim_core, padelpy, mordredcommunity and mhfp for data splits used only in
# training. The service never uses them, so remove them, and fail the build if any comes back.
COPY requirements.txt constraints.txt ./
RUN pip install --no-cache-dir --extra-index-url https://download.pytorch.org/whl/cpu -r requirements.txt -c constraints.txt \
  && pip uninstall --yes aimsim_core padelpy mordredcommunity mhfp \
  && python -c "import importlib.util, sys; found = [m for m in ('aimsim', 'padelpy', 'mordred', 'mhfp') if importlib.util.find_spec(m)]; sys.exit(f'Unwanted packages in the image: {found}' if found else 0)"

COPY app.py bde.py NOTICES.md ./
COPY model ./model

RUN useradd --system --no-create-home app
USER app

EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=4)"
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
