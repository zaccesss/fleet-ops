# the container the scheduler's "containers" route runs. It is the same entry point as the
# workflow, so both routes mirror identically and either can stand in for the other.
# pinned by digest so a rebuild gets the same base. Dependabot moves the digest forward.
FROM python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016

RUN apt-get update \
    && apt-get install -y --no-install-recommends git git-lfs ca-certificates \
    && rm -rf /var/lib/apt/lists/* \
    && git lfs install --system

# runs as an unprivileged user, since nothing here needs root
RUN useradd --create-home --uid 10001 mirror
WORKDIR /app
COPY pyproject.toml requirements.txt ./
COPY fleet_common ./fleet_common
COPY mirror ./mirror
COPY backup ./backup
RUN pip install --no-cache-dir --require-hashes -r requirements.txt \
    && pip install --no-cache-dir --no-deps --no-build-isolation -e .

USER mirror
ENTRYPOINT ["python", "-m"]
CMD ["mirror"]
