

Google Dorks (Golden - Use on Bing too):

    site:docs.google.com/spreadsheets "Target"
    site:groups.google.com "Target"
    intitle:"Swagger UI" site:target.com
    site:target.com inurl:login | inurl:signin | intitle:Login | intitle:"sign in" | inurl:auth
    site:domain.com inurl:view inurl:private ext:pdf
    site:domain.com inurl:upload ext:pdf
    site:domain.com inurl:uploads ext:pdf
    site:domain.com inurl:internal ext:pdf
    site:domain.com inurl:storage ext:pdf
    site:domain.com inurl:download ext:pdf
    site:domain.com inurl:webview ext:pdf
    site:domain.com inurl:content ext:pdf
    site:domain.com inurl:_data ext:pdf
    site:domain.com inurl:<keyword> ext:pdf -docs -doc -documentation -form -draft -application -sample -template -public
    site:domain.com ext:py
    intitle:"Dashboard [Jenkins]" Credentials
    inurl:/api/v1/splashmodal site:domain.com
    site:domain.com "Choose File"
    site:domain.com "No file chosen"
    site:domain.com "Upload"
    site:domain.com "Upload here"
    site:domain.com "Upload a file"
    site:domain.com "Please upload your"
    site:*<*.target.com intext:"login" | intitle:"login" | inurl:"login" | intext:"username" | intitle:"username" | inurl:"username" | intext:"password" | intitle:"password" | inurl:"password"
    site:*.redacted.com -www -www1 -blog

GitHub Dorks (Golden):

    target.com SECRET_KEY | DB_PASSWORD
    target.com "INSERT INTO users"
    target.com "aws_access_key_id" "aws_secret_access_key"
    target.com "Authorization: Bearer"
    target.com "client_id" "client_secret"
    target.com "password="
    target.com "BEGIN RSA PRIVATE KEY"
    target.com "mongodb://username:password@"
    target.com "MYSQL_ROOT_PASSWORD"
    target.com "smtp_pass"
    target.com filename:vim_settings.xml
    service-now password | okta.com | looker.com secret "target"
    org:companyname "AWS_ACCESS_KEY_ID:"
    org:"company" ftp_user AND ftp_password AND ftp_host
    Find users related to company: https://github.com/search?q=COMPANY_NAME&type=users (Use as link)
    http.html:"apollo-adminservice"

