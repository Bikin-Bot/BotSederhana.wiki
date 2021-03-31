Plugin ini tetap dapat digunakan jika tidak menggunakan library `butthx` ganti `bot.update` dengan `update` data dari library yang anda gunakan
### Instalasi 
Install library plugin terlebih dahulu. 
`1-INkqNO6Gwy2ldPAwIDj4wS6b0QDatEIUce7YY3Wl63fkoisaf1sQlzx`
bikin variable di bawah var bot ...
```javascript
var captcha = new plugin.captcha("token bot","username bot tanpa @")
```
### Handle new member
Taruh kode ini di dalam fungsi doPost atau di periksaPesan.

```javascript
captcha.run(bot.update,"api url","api key")
```
catatan api url tidak perlu slash `/` di belakang.

Jika sudah silakan deploy.
### Mendapatkan Api url dan key
Api url dan key didapat dari deploy ke heroku.
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/butthx/privateApi/tree/main)

isi `key` pada saat deploy. `key` ini adalah api key yang di perlukan. api url biasanya `https://<nama aplikasi di heroku>.herokuapp.com`
ganti `<nama aplikasi di heroku>` dengan nama aplikasi kamu.