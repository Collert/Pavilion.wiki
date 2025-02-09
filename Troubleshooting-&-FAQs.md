## Common Issues & Fixes

### **Database Not Found**
**Issue:** Application fails to connect to the database.
**Solution:**
- Ensure the database service is running.
- Check that database credentials in the environment variables are correct.
- Run migrations using:
  ```bash
  python manage.py migrate
  ```

### **Static Files Not Loading**
**Issue:** CSS, JavaScript, or images are missing.
**Solution:**
- Run the following command to collect static files:
  ```bash
  python manage.py collectstatic --noinput
  ```
- Ensure your web server (e.g., Nginx) is properly configured to serve static files.

### **POS Device Not Authorized**
**Issue:** A device cannot access the POS system.
**Solution:**
- On the authorization screen, log in using manager credentials and enter a friendly name for the device.
- Try to log in again.
- For devices that auto-clear cache (e.g. kiosks), pass the device token (can be found in the database) as a `device-token` URL parameter

---

## Debugging Tips
- Use **logs** to check for errors:
  ```bash
  tail -f /path/to/debug.log
  ```
- Start Django’s shell for interactive debugging:
  ```bash
  python manage.py shell
  ```
- Use the Django debug toolbar in development to inspect database queries and performance.


For persistent issues, open an issue on GitHub or ask in Discussions.
