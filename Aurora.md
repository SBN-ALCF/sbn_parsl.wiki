# Getting started on Aurora

This Wiki follows key ideas from different help pages provided by ALCF:
- [Python on Aurora](https://docs.alcf.anl.gov/aurora/data-science/python/)
- [Parsl on Aurora](https://docs.alcf.anl.gov/aurora/workflows/parsl/)

`sbnd_parsl` should be run in a virtual environment. On Aurora, create the environment via

```
module load frameworks
python3 -m venv ~/.venv/sbn --system-site-packages
source ~/.venv/sbn/bin/activate
pip install parsl[monitoring]
```