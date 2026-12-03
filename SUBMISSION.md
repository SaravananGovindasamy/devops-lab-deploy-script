# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `deploy.sh`: your deployment script, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Walk through your script step by step. Which part guarantees the site never serves a half-copied release, and why does swapping a symlink do that?

**Your answer:**

We always try to copy the incoming to a temp before we move/rename it to the actual release folder, so if the copy failed, it never reaches the actual release. Also, we do the an atomic process where we try to build a new symlink to point to a new version which is never a partially updated release. See block 3 and function switch_to().  

### Q2. Paste what your script printed when it deployed the broken version v1.2.0. How did it detect the problem and what exactly did it do to recover?

**Your answer:**

`sarav@Saravanan:~/devops-lab-deploy-script$ ./deploy.sh v1.2.0
16:19:20 deploy v1.2.0 (previous: v1.5.0)
16:19:20 copying ...
16:19:20 switching current -> v1.2.0
16:19:32 health check FAILED, rolling back to v1.5.0 ...
16:19:33 rolled back to v1.5.0`

The script did a health check after switching version and FAILED. It immediately attempted a rollback on the previous (stable/running) version, v1.5.0 in my case, and successfuully rolled back.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

`sarav@Saravanan:~/devops-lab-deploy-script$ ./verify.sh
== The script ==
PASS  deploy.sh exists and is executable
PASS  valid bash syntax
PASS  uses strict mode (set -euo pipefail)
PASS  uses a trap for cleanup
PASS  has a usage message
== Bad input ==
PASS  no arguments: usage and exit code 2
PASS  unknown version: exit code 2, nothing deployed
== First deploys ==
Terminated                 setsid nohup python3 app.py > "$H/app.log" 2>&1
PASS  v1.0.0 deploys (exit 0)
PASS  current points at releases/v1.0.0
PASS  the app answers with version 1.0.0
PASS  v1.1.0 deploys (exit 0) and is live
== The broken release ==
PASS  v1.2.0 is unhealthy: the script exits non-zero
PASS  ...and rolled back: current is still v1.1.0
PASS  ...and the site is up and serving 1.1.0
PASS  ...and the output says what happened (rollback)
== Repeat, prune, log ==
PASS  deploying the current version again is harmless (exit 0)
PASS  v1.5.0 is live after three more deploys
PASS  at most 3 release directories are kept
PASS  no temp or half-copied directories are left behind
PASS  the current release was never pruned
PASS  deploy.log has timestamped lines for every step

ALL CHECKS PASSED (21/21)`

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

`sarav@Saravanan:~/devops-lab-deploy-script$ ./verify-teardown.sh
PASS  /home/sarav/deploy-lab is gone
PASS  the app is stopped (nothing listens on 8090)
PASS  no 'python3 app.py' process is left

TEARDOWN VERIFIED (3/3)`
