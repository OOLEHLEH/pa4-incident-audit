
# NET2008 Practical Assessment 4 — Pipeline Incident Audit

## Fault 1 — Incorrect device field in linkwatch.py

**Symptom:** The program was reading the wrong information for the device when processing the log file.

**Cause:** The code was using `parts[2]` instead of `parts[1]` to get the device name.

**Fix:** Changed `parts[2]` to `parts[1]` so the program reads the correct field.

**Prevent:** Check that the program is reading the correct fields from the log file and test it with a few different entries.


## Fault 2 — Comment lines not skipped in linkwatch.py

**Symptom:** The program was not properly ignoring comment lines in the log file.

**Cause:** The code already skipped empty lines, but it did not check for lines starting with `#`.

**Fix:** Added a condition to skip both empty lines and comment lines.

**Prevent:** Test the program with log files containing comments, blank lines, and regular entries to make sure they are handled correctly.


## Fault 3 — Incorrect Python matrix variable in .github/workflows/ci.yml

**Symptom:** The GitHub Actions workflow was using a Python variable that did not match the one defined in the matrix.

**Cause:** The matrix was named `python-version`, but the workflow was trying to use `matrix.python`.

**Fix:** Changed `matrix.python` to `matrix.python-version` so it matches the name defined in the workflow.

**Prevent:** Double check variable names in the workflow to make sure they match wherever they are being used.


## Fault 4 — Jenkins pipeline built the image before testing

**Symptom:** The Jenkins pipeline was building the Docker image before running the tests.

**Cause:** The Build image stage was placed before the Test stage in the Jenkinsfile.

**Fix:** Moved the Test stage before the Build image stage so the tests run first.

**Prevent:** Make sure tests are completed before moving on to building or packaging an application.


## Fault 5 — Incorrect exposed port in Dockerfile

**Symptom:** The Dockerfile was exposing a different port from the one the application actually uses.

**Cause:** The Dockerfile had port 8080, but the application listens on port 8814.

**Fix:** Changed the exposed port from 8080 to 8814.

**Prevent:** Check the application's listening port before setting up the Docker configuration.


## Fault 6 — Incorrect port mapping in compose.yaml

**Symptom:** The port mapping in the Compose file was not written in the correct format.

**Cause:** The ports setting was written as a single value instead of a list.

**Fix:** Changed the ports setting to use a list containing "8814:8814".

**Prevent:** Check the YAML formatting and make sure the settings use the correct structure.


## Fault 7 — Incorrect application directory variable in ansible/site.yml

**Symptom:** The Ansible playbook was using a directory variable that was not defined in the configuration.

**Cause:** The playbook used `app_folder`, but the variable was actually named `app_dir` in the Ansible variables file.

**Fix:** Changed `app_folder` to `app_dir` so it matches the variable defined in the configuration.

**Prevent:** Check that the variable names used in the playbook match the names defined in the Ansible configuration files.


## Fault 8 — Ansible handler name mismatch in ansible/site.yml

**Symptom:** The Ansible tasks were notifying a handler, but the handler name did not match.

**Cause:** The tasks used `Restart linkwatch`, while the handler was named `Restart Linkwatch`. The capitalization was different.

**Fix:** Changed the handler name to `Restart linkwatch` so it matches the notification used by the tasks.

**Prevent:** Double check that handler names and notification names match exactly, including capitalization.

## Optional

**R1 — Nagios:** The HTTP service used `bytown-web`, but the defined host was `bytown-web-14`. Changed the service host name to `bytown-web-14` in `optional/bytown.cfg`.

**R2 — Elasticsearch bulk file:** One event used the index name `bytown-event` instead of `bytown-events`. Corrected the index name in `optional/events.ndjson`.
