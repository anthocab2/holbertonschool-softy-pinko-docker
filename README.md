# Holberton School — Softy Pinko Docker

Introductory Docker coursework containing two container exercises.

| Exercise | Checked-in source | Purpose |
| --- | --- | --- |
| Task 0 | [Dockerfile](task0/Dockerfile) | Start from Ubuntu and print a greeting. |
| Task 1 | [Dockerfile](task1/Dockerfile) · [Flask API](task1/api.py) | Package a Flask application with a `/api/hello` endpoint on port 5252. |

## Scope and reproducibility

The original Dockerfiles use a floating Ubuntu image tag and install dependencies without pinned versions. They are retained as academic exercises, not a hardened or reproducible production deployment. This documentation update does not claim fresh Docker builds or runtime tests.

Anthony Caban · [Professional portfolio](https://github.com/anthocab2)
