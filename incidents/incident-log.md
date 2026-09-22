# IT Support Home Lab – Incident Log

Hands-on troubleshooting incidents performed in a virtualized Kali Linux environment.

---

## Incident #001 – Basic Network Checks

**Issue:**
Performed basic network connectivity checks.

**Troubleshooting:**

* Checked network interface configuration using `ip addr`.
* Verified local gateway connectivity using `ping`.
* Tested external IP connectivity.
* Tested DNS resolution using a domain name.
* Checked routing information using `ip route`.
* Checked DNS configuration using `/etc/resolv.conf`.
* Verified HTTPS connectivity using `curl`.

**Diagnosis:**
Network connectivity, routing, and DNS resolution were functioning normally.

**Resolution:**
No corrective action was required.

**Verification:**
Successfully reached the local gateway, external IP, and domain name.

**Status:** Resolved

---

## Incident #002 – HTTPS Connectivity

**Issue:**
Performed an HTTPS connectivity check.

**Troubleshooting:**

* Sent an HTTPS request using `curl -I`.
* Reviewed the HTTP response and redirect.

**Diagnosis:**
HTTPS connectivity was working normally.

**Resolution:**
No corrective action was required.

**Verification:**
Received an HTTP/2 response with a redirect to the secure Google domain.

**Status:** Resolved

---

## Incident #003 – Network Interface Down

**Issue:**
Simulated a network interface failure.

**Troubleshooting:**

* Checked the network interface state.
* Identified that `eth0` was down.
* Tested connectivity after the interface was disabled.

**Diagnosis:**
The network interface was down.

**Resolution:**

* Brought the `eth0` interface back up.

**Verification:**
Successfully restored connectivity and verified access using `ping`.

**Status:** Resolved

---

## Incident #004 – DNS Resolution Failure

**Issue:**
Simulated a DNS resolution failure.

**Troubleshooting:**

* Checked the existing DNS configuration.
* Created a backup of `/etc/resolv.conf`.
* Replaced the DNS server with an invalid address.
* Tested domain-name resolution.
* Tested direct IP connectivity.

**Diagnosis:**
Network connectivity was available, but DNS resolution failed because of an invalid DNS server configuration.

**Resolution:**

* Restored the original DNS configuration from the backup.

**Verification:**
Domain-name resolution and connectivity were successfully restored.

**Status:** Resolved

---

## Incident #005 – Service Failure

**Issue:**
Simulated a stopped system service using `cron`.

**Troubleshooting:**

* Checked the `cron` service status.
* Stopped the service.
* Verified that the service became inactive.

**Diagnosis:**
The `cron` service was stopped.

**Resolution:**

* Started the `cron` service again.

**Verification:**
Confirmed that the service returned to an active state.

**Status:** Resolved

---

## Incident #006 – Disk Space Issue

**Issue:**
Simulated increased disk space usage.

**Troubleshooting:**

* Checked disk usage using `df -h`.
* Created a temporary 5 GB test file.
* Checked disk usage again.
* Verified the size of the temporary file.

**Diagnosis:**
Increased disk usage was caused by the temporary test file.

**Resolution:**

* Removed the temporary test file.

**Verification:**
Disk usage returned from 35% to the original 28%.

**Status:** Resolved

---

## Incident #007 – High CPU Usage

**Issue:**
Simulated high CPU usage.

**Troubleshooting:**

* Checked running processes and CPU usage.
* Identified a `yes` process consuming approximately 100% CPU.
* Recorded the process ID.

**Diagnosis:**
A running process was consuming excessive CPU resources.

**Resolution:**

* Terminated the process using its PID.

**Verification:**
Confirmed that the process was no longer running.

**Status:** Resolved

---

## Incident #008 – High Memory Usage

**Issue:**
Simulated increased memory usage.

**Troubleshooting:**

* Checked memory usage using `free -h`.
* Recorded the initial memory usage.
* Created a temporary process that allocated approximately 500 MB of memory.
* Checked memory usage while the process was running.

**Diagnosis:**
A temporary process was consuming additional memory resources.

**Resolution:**

* Released the allocated memory by ending the temporary process.

**Verification:**
Memory usage returned close to the original level.

**Status:** Resolved

---

## Incident #009 – File Permissions Issue

**Issue:**
Simulated a file permission problem.

**Troubleshooting:**

* Created a test file.
* Checked the initial file permissions.
* Changed the permissions to `000`.
* Attempted to read the file.
* Confirmed a `Permission denied` error.

**Diagnosis:**
The file did not have sufficient permissions for the current user to read it.

**Resolution:**

* Changed the file permissions back to `644`.

**Verification:**
Successfully read the file after restoring the permissions.

**Status:** Resolved

---

## Incident #010 – SSH Service Failure

**Issue:**
Simulated an SSH service failure.

**Troubleshooting:**

* Checked the SSH service status.
* Confirmed that the service was initially active.
* Stopped the SSH service.
* Verified that the service became inactive.

**Diagnosis:**
The SSH service was stopped.

**Resolution:**

* Started the SSH service again.

**Verification:**
Confirmed that the SSH service returned to an active state.

**Status:** Resolved

---

## Skills Practiced

* Basic network troubleshooting
* Network connectivity testing
* DNS troubleshooting
* Linux service management
* Disk space troubleshooting
* CPU and memory troubleshooting
* File permissions
* SSH service management
* Command-line troubleshooting
* Incident documentation
* Verification after corrective actions
# IT Support Home Lab – Incident Log

Hands-on troubleshooting incidents performed in a virtualized Kali Linux environment.

---

## Incident #001 – Basic Network Checks

**Issue:**
Performed basic network connectivity checks.

**Troubleshooting:**

* Checked network interface configuration using `ip addr`.
* Verified local gateway connectivity using `ping`.
* Tested external IP connectivity.
* Tested DNS resolution using a domain name.
* Checked routing information using `ip route`.
* Checked DNS configuration using `/etc/resolv.conf`.
* Verified HTTPS connectivity using `curl`.

**Diagnosis:**
Network connectivity, routing, and DNS resolution were functioning normally.

**Resolution:**
No corrective action was required.

**Verification:**
Successfully reached the local gateway, external IP, and domain name.

**Status:** Resolved

---

## Incident #002 – HTTPS Connectivity

**Issue:**
Performed an HTTPS connectivity check.

**Troubleshooting:**

* Sent an HTTPS request using `curl -I`.
* Reviewed the HTTP response and redirect.

**Diagnosis:**
HTTPS connectivity was working normally.

**Resolution:**
No corrective action was required.

**Verification:**
Received an HTTP/2 response with a redirect to the secure Google domain.

**Status:** Resolved

---

## Incident #003 – Network Interface Down

**Issue:**
Simulated a network interface failure.

**Troubleshooting:**

* Checked the network interface state.
* Identified that `eth0` was down.
* Tested connectivity after the interface was disabled.

**Diagnosis:**
The network interface was down.

**Resolution:**

* Brought the `eth0` interface back up.

**Verification:**
Successfully restored connectivity and verified access using `ping`.

**Status:** Resolved

---

## Incident #004 – DNS Resolution Failure

**Issue:**
Simulated a DNS resolution failure.

**Troubleshooting:**

* Checked the existing DNS configuration.
* Created a backup of `/etc/resolv.conf`.
* Replaced the DNS server with an invalid address.
* Tested domain-name resolution.
* Tested direct IP connectivity.

**Diagnosis:**
Network connectivity was available, but DNS resolution failed because of an invalid DNS server configuration.

**Resolution:**

* Restored the original DNS configuration from the backup.

**Verification:**
Domain-name resolution and connectivity were successfully restored.

**Status:** Resolved

---

## Incident #005 – Service Failure

**Issue:**
Simulated a stopped system service using `cron`.

**Troubleshooting:**

* Checked the `cron` service status.
* Stopped the service.
* Verified that the service became inactive.

**Diagnosis:**
The `cron` service was stopped.

**Resolution:**

* Started the `cron` service again.

**Verification:**
Confirmed that the service returned to an active state.

**Status:** Resolved

---

## Incident #006 – Disk Space Issue

**Issue:**
Simulated increased disk space usage.

**Troubleshooting:**

* Checked disk usage using `df -h`.
* Created a temporary 5 GB test file.
* Checked disk usage again.
* Verified the size of the temporary file.

**Diagnosis:**
Increased disk usage was caused by the temporary test file.

**Resolution:**

* Removed the temporary test file.

**Verification:**
Disk usage returned from 35% to the original 28%.

**Status:** Resolved

---

## Incident #007 – High CPU Usage

**Issue:**
Simulated high CPU usage.

**Troubleshooting:**

* Checked running processes and CPU usage.
* Identified a `yes` process consuming approximately 100% CPU.
* Recorded the process ID.

**Diagnosis:**
A running process was consuming excessive CPU resources.

**Resolution:**

* Terminated the process using its PID.

**Verification:**
Confirmed that the process was no longer running.

**Status:** Resolved

---

## Incident #008 – High Memory Usage

**Issue:**
Simulated increased memory usage.

**Troubleshooting:**

* Checked memory usage using `free -h`.
* Recorded the initial memory usage.
* Created a temporary process that allocated approximately 500 MB of memory.
* Checked memory usage while the process was running.

**Diagnosis:**
A temporary process was consuming additional memory resources.

**Resolution:**

* Released the allocated memory by ending the temporary process.

**Verification:**
Memory usage returned close to the original level.

**Status:** Resolved

---

## Incident #009 – File Permissions Issue

**Issue:**
Simulated a file permission problem.

**Troubleshooting:**

* Created a test file.
* Checked the initial file permissions.
* Changed the permissions to `000`.
* Attempted to read the file.
* Confirmed a `Permission denied` error.

**Diagnosis:**
The file did not have sufficient permissions for the current user to read it.

**Resolution:**

* Changed the file permissions back to `644`.

**Verification:**
Successfully read the file after restoring the permissions.

**Status:** Resolved

---

## Incident #010 – SSH Service Failure

**Issue:**
Simulated an SSH service failure.

**Troubleshooting:**

* Checked the SSH service status.
* Confirmed that the service was initially active.
* Stopped the SSH service.
* Verified that the service became inactive.

**Diagnosis:**
The SSH service was stopped.

**Resolution:**

* Started the SSH service again.

**Verification:**
Confirmed that the SSH service returned to an active state.

**Status:** Resolved

---

## Skills Practiced

* Basic network troubleshooting
* Network connectivity testing
* DNS troubleshooting
* Linux service management
* Disk space troubleshooting
* CPU and memory troubleshooting
* File permissions
* SSH service management
* Command-line troubleshooting
* Incident documentation
* Verification after corrective actions
# IT Support Home Lab – Incident Log

Hands-on troubleshooting incidents performed in a virtualized Kali Linux environment.

---

## Incident #001 – Basic Network Checks

**Issue:**
Performed basic network connectivity checks.

**Troubleshooting:**

* Checked network interface configuration using `ip addr`.
* Verified local gateway connectivity using `ping`.
* Tested external IP connectivity.
* Tested DNS resolution using a domain name.
* Checked routing information using `ip route`.
* Checked DNS configuration using `/etc/resolv.conf`.
* Verified HTTPS connectivity using `curl`.

**Diagnosis:**
Network connectivity, routing, and DNS resolution were functioning normally.

**Resolution:**
No corrective action was required.

**Verification:**
Successfully reached the local gateway, external IP, and domain name.

**Status:** Resolved

---

## Incident #002 – HTTPS Connectivity

**Issue:**
Performed an HTTPS connectivity check.

**Troubleshooting:**

* Sent an HTTPS request using `curl -I`.
* Reviewed the HTTP response and redirect.

**Diagnosis:**
HTTPS connectivity was working normally.

**Resolution:**
No corrective action was required.

**Verification:**
Received an HTTP/2 response with a redirect to the secure Google domain.

**Status:** Resolved

---

## Incident #003 – Network Interface Down

**Issue:**
Simulated a network interface failure.

**Troubleshooting:**

* Checked the network interface state.
* Identified that `eth0` was down.
* Tested connectivity after the interface was disabled.

**Diagnosis:**
The network interface was down.

**Resolution:**

* Brought the `eth0` interface back up.

**Verification:**
Successfully restored connectivity and verified access using `ping`.

**Status:** Resolved

---

## Incident #004 – DNS Resolution Failure

**Issue:**
Simulated a DNS resolution failure.

**Troubleshooting:**

* Checked the existing DNS configuration.
* Created a backup of `/etc/resolv.conf`.
* Replaced the DNS server with an invalid address.
* Tested domain-name resolution.
* Tested direct IP connectivity.

**Diagnosis:**
Network connectivity was available, but DNS resolution failed because of an invalid DNS server configuration.

**Resolution:**

* Restored the original DNS configuration from the backup.

**Verification:**
Domain-name resolution and connectivity were successfully restored.

**Status:** Resolved

---

## Incident #005 – Service Failure

**Issue:**
Simulated a stopped system service using `cron`.

**Troubleshooting:**

* Checked the `cron` service status.
* Stopped the service.
* Verified that the service became inactive.

**Diagnosis:**
The `cron` service was stopped.

**Resolution:**

* Started the `cron` service again.

**Verification:**
Confirmed that the service returned to an active state.

**Status:** Resolved

---

## Incident #006 – Disk Space Issue

**Issue:**
Simulated increased disk space usage.

**Troubleshooting:**

* Checked disk usage using `df -h`.
* Created a temporary 5 GB test file.
* Checked disk usage again.
* Verified the size of the temporary file.

**Diagnosis:**
Increased disk usage was caused by the temporary test file.

**Resolution:**

* Removed the temporary test file.

**Verification:**
Disk usage returned from 35% to the original 28%.

**Status:** Resolved

---

## Incident #007 – High CPU Usage

**Issue:**
Simulated high CPU usage.

**Troubleshooting:**

* Checked running processes and CPU usage.
* Identified a `yes` process consuming approximately 100% CPU.
* Recorded the process ID.

**Diagnosis:**
A running process was consuming excessive CPU resources.

**Resolution:**

* Terminated the process using its PID.

**Verification:**
Confirmed that the process was no longer running.

**Status:** Resolved

---

## Incident #008 – High Memory Usage

**Issue:**
Simulated increased memory usage.

**Troubleshooting:**

* Checked memory usage using `free -h`.
* Recorded the initial memory usage.
* Created a temporary process that allocated approximately 500 MB of memory.
* Checked memory usage while the process was running.

**Diagnosis:**
A temporary process was consuming additional memory resources.

**Resolution:**

* Released the allocated memory by ending the temporary process.

**Verification:**
Memory usage returned close to the original level.

**Status:** Resolved

---

## Incident #009 – File Permissions Issue

**Issue:**
Simulated a file permission problem.

**Troubleshooting:**

* Created a test file.
* Checked the initial file permissions.
* Changed the permissions to `000`.
* Attempted to read the file.
* Confirmed a `Permission denied` error.

**Diagnosis:**
The file did not have sufficient permissions for the current user to read it.

**Resolution:**

* Changed the file permissions back to `644`.

**Verification:**
Successfully read the file after restoring the permissions.

**Status:** Resolved

---

## Incident #010 – SSH Service Failure

**Issue:**
Simulated an SSH service failure.

**Troubleshooting:**

* Checked the SSH service status.
* Confirmed that the service was initially active.
* Stopped the SSH service.
* Verified that the service became inactive.

**Diagnosis:**
The SSH service was stopped.

**Resolution:**

* Started the SSH service again.

**Verification:**
Confirmed that the SSH service returned to an active state.

**Status:** Resolved

---

## Skills Practiced

* Basic network troubleshooting
* Network connectivity testing
* DNS troubleshooting
* Linux service management
* Disk space troubleshooting
* CPU and memory troubleshooting
* File permissions
* SSH service management
* Command-line troubleshooting
* Incident documentation
* Verification after corrective actions

