# plc-water-modern: plc-water's sibling, same RO plant control program, run
# on pymodbus 3.16's current server stack (SimDevice/SimData + action
# callback) instead of the classic 3.6.x synchronous datastore. See plc.py
# for why that rewrite was needed, not just a version bump.
FROM python:3.12-slim

RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /plc
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN mkdir -p /plc/logic/runtime && cp /plc/logic/golden_water.py /plc/logic/runtime/active.py

EXPOSE 502 8080
CMD ["python", "-u", "plc.py"]
