http://localhost:9000/application/o/sentinel-app/.well-known/openid-configuration

Test
http://localhost:9000/application/o/authorize/?client_id=MaG8tRibczFCjfx1zc7ZQDTVDi7BCjgpKxkipwQ9&response_type=code&redirect_uri=http://localhost:3000/callback&scope=openid%20email%20profile

code = 3c9a475ecc5a4244b19d7caf849a15e7

curl -X POST http://localhost:9000/application/o/token/ \
  -d "grant_type=authorization_code" \
  -d "client_id=MaG8tRibczFCjfx1zc7ZQDTVDi7BCjgpKxkipwQ9" \
  -d "client_secret=5tv8fHAOTB9utjtryZfM2kxnMknPCAvA8oISzXO5y5LSWSisCysuLEIT5tS1r5Z4wuO1Jx0166qa8nFBH8k1Jhx1Yj5wiOv2aaLRsgiC20PLw8d6MSN0IurpNizRtdeT" \
  -d "code=b0da5ae9fcc74082bd12a31e35e5a764" \
  -d "redirect_uri=http://localhost:3000/callback"