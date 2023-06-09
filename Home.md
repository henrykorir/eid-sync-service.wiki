Welcome to the eid-sync-service wiki!
This wiki is intended to bootstrap a new programmer with the understanding of how etl([Etract, Transform, and Load)](https://en.wikipedia.org/wiki/Extract,_transform,_load) creates lab queues to be processed by [eid process service](https://github.com/AMPATH/eid-process-queue).
The code is responsible for the following:
1. Read results from the lab systems (AMPATH and Alupe) and synchronizes them into lab orders to be recognizable in the etl server
2. Reads appointments from lab systems (AMPATH and Alupe) and synchronizes them into appointments to be understood by etl server
3. Matches appointments with orders in the etl server using person uuid.
# Diagram
-TBC