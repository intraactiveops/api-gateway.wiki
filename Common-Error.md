# Upload Profile Picture
If cannot upload photo, always check that env() is working in UserProfilePicture

# ENV is empty
For unknown reason, just run these commands:
```
php artisan config:cache
php artisan config:clear
php artisan cache:clear
```