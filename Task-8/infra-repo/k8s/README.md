# XOps Challenge - ConfigMaps vs Secrets

## 🎯 Objective
Demonstrate how to manage non-sensitive configurations using Kubernetes ConfigMaps and compare them with Secrets.

## ✅ Steps Performed
1. Created ConfigMap `app-config` with:
   - APP_MODE=dev
   - FEATURE_X_ENABLED=true
2. Injected ConfigMap as environment variables into `config-env-pod`.
3. Mounted ConfigMap as files into `/etc/config` in `config-vol-pod`.
4. Created a Secret `db-secret` and injected it into a pod `secret-env-pod`.
5. Verified environment variables and mounted file outputs.

## 📸 Screenshots
- Pod env values (APP_MODE and FEATURE_X_ENABLED)
- Mounted files from ConfigMap
- Secret environment variables




BY...

V Shobana.....
