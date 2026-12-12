# Linux service troubleshooting lab

Status: guided exercise; not yet executed or verified by the portfolio owner.

## Objective
Diagnose a stopped web service in a disposable Ubuntu VM using systemd and logs.

## Setup
Use a local Ubuntu VM with systemd. Install nginx with:
```bash
sudo apt update
sudo apt install nginx
systemctl status nginx --no-pager
curl -I http://localhost
```

## Simulate and investigate
Only on your own lab VM:
```bash
sudo systemctl stop nginx
systemctl status nginx --no-pager
sudo journalctl -u nginx -n 50 --no-pager
ss -ltn
curl -I http://localhost
```
Observe the inactive service and failed HTTP request. Review the logs before restoring service.

## Restore and verify
```bash
sudo systemctl start nginx
systemctl is-active nginx
curl -I http://localhost
```
Expected: active service and a successful HTTP response. Record actual results rather than assuming success.

## Evidence checklist
- [ ] Baseline command output
- [ ] Failure symptoms and relevant logs
- [ ] Explanation of root cause
- [ ] Recovery verification
- [ ] Cleanup: stop nginx or remove the disposable VM when finished
