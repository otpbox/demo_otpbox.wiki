# OTPBOX Documentation
## Quick start
### 1. Login Create 1 OTPBox profile and get a secretKey
http://my.otpbox.vn/
### 2. Setup
#### Web browser
##### Sample 1: User manually enters the mobile phone number
```html
<script type='text/javascript' charset='UTF-8' src="https://otpbox.test/load/bundle.js?secretKey={secretKey}"></script>
<script type='text/javascript'>
__otpboxFrame.show();
</script>
```
##### Sample 2: System set a phone number
```html
<script type='text/javascript' charset='UTF-8' src="https://otpbox.test/load/bundle.js?secretKey={secretKey}"></script>
<script type='text/javascript'>
__otpboxFrame.run({
    phoneNumber: '[0903123123]'
});
</script>
```
##### Full demo
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title website</title>
</head>
<body>

<div>Content your website....</div>


<!-- embed OTPBox script here -->
<script type='text/javascript' charset='UTF-8' src="https://otpbox.test/load/bundle.js?secretKey="></script>
<script type='text/javascript'>

// Onboarding: OTPBox will get user's mobile phone and send pin code to user
__otpboxFrame.show();

// ========= OR =========

// Form: you can push user's mobile phone to OTPBox
__otpboxFrame.run({
   phoneNumber: '[0903123123]'
});
</script>
</body>
</html>
```
#### IOS
Update soon!
#### Android
Update soon!
## Documentation
## Contributing
## License
Copyright (c) 2020 Vietguys

