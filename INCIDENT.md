# PA4 - Pipeline Incident Audit

Seed: 18

## Fault 1: Incorrect uptime percentage

Symptom: The uptime function returned 1.0 instead of 100.0 when all devices were up.

Cause: The function returned a decimal ratio instead of a percentage.

Fix: In linkwatch.py, I multiplied the division result by 100 before rounding.

Prevent: Run automated unit tests to verify percentage calculations before merging code.

## Fault 2: Incorrect management port calculation

Symptom: the managment port for device 3 returned the wrong number instead of 9183.

Cause: the function ,ultiplied the seed by 100, it should have been 10.

Fix: in linkedwatch.py, i changed the seed multiplier from 100 to 10.

prevent: test to verfy port #.


## Fault 3: Incorrect average latency calculation

Symptom: The sample log returned an average latency of 5.0 ms instead of 10.0 ms. The shipped log also returned 10.2 ms instead of 13.1 ms.

Cause: The function divided the combined latency of active devices by the total number of devices, including inactive ones.

Fix: In linkwatch.py, I replaced len(records) with len(up) so that only active devices are included in the average calculation.

Prevent: Use unit tests containing a mixture of active and inactive devices to verify average latency calculations.

## Fault 4: Incorrect GitHub Actions branch

Symptom: The CI workflow was configured to trigger on pushes to master instead of main.

Cause: The branch specified in the workflow did not match the repository's main branch.

Fix: In .github/workflows/ci.yml, I changed the push trigger branch from master to main.

Prevent: Verify that CI workflow triggers match the repository's default branch.


## Fault 5: Incorrect Jenkins virtual environment usage

Symptom: The Jenkins Test stage attempted to run pytest outside the virtual environment created during the Install stage.

Cause: Pytest was installed inside .venv, but the Test stage did not reference its executable.

Fix: In Jenkinsfile, I replaced pytest -q with .venv/bin/pytest -q.

Prevent: Make surev to reference virtual environment executables when running commands across pipeline stages.


## Fault 6: Missing server.py in Docker image

Symptom: The Dockerfile attempts to execute server.py, but the file is not copied into the image.

Cause: The copy instruction for server.py was missing from the Dockerfile.

Fix: In Dockerfile, I added copy server.py ./ to include the server application in the image.

Prevent: Test container startup after building the Docker image to make sure all required application files are present.


## Fault 7: Incorrect Docker Compose port mapping

Symptom: pretty much bad syntax, the ports field in compose.yaml was defined as a single string instead of a list.

Cause: Docker Compose requires port mappings to be defined as a list of entries.

Fix: In compose.yaml, I changed the ports field into a YAML list while keeping the original port numbers.

Prevent: Run docker compose config to validate the configuration before deployment.


## Fault 8: Incorrect Ansible inventory group

Symptom: The playbook targeted webservers, but no group with that name existed in the inventory.

Cause: The host group specified in the playbook did not match the inventory group named web.

Fix: In ansible/site.yml, I changed hosts from webservers to web.

Prevent: Use ansible-playbook --list-hosts to verify that the intended hosts are targeted.
