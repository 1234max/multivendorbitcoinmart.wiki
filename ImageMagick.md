# ImageMagick

Currently, the application invokes ImageMagick binaries directly as the same user (used for file upload and captcha generation). For higher security, consider modify the source (File upload, Captchas) to invoke the commands as a different user with less privileges.