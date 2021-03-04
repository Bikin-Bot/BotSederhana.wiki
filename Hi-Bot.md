Hai. Bagaimana kabar kalian? semoga baik baik saja. 
dikesempatan kali ini saya akan memberikan tutorial membuat bot menggunakan library butthx.

### Daftar Isi
 [Membuat variable](#membuat-variable)  
 [Membuat fungsi untuk menghandle pesan dari pengguna bot](#membuat-fungsi-untuk-menghandle-pesan-dari-pengguna-bot)  
 [Deploy dan setWebhook](#deploy-dan-setwebhook)  
 [Catatan](#catatan)  
 [Bikin bot](#bikin-bot)  
### Membuat variable
```javascript
var bot = new butthx.bot('TOKEN_BOT_MU')
```
Ganti tulisan token bot mu dengan token yang kamu dapat dari [@botFather](https://t.me/BotFather). Bagaimana cara dapetin token bot? ikuti tutorial [ini](#bikin-bot)

### Membuat fungsi untuk menghandle pesan dari pengguna bot
```javascript
function doPost(e){
  bot.handleUpdate(e)
  bot.command('start',(res)=>{
    bot.reply('Hi,Welcome!')
  })
  //-- Tambahan fungsi/fitur baru taruh di bawah sini --//
    //-- mulai dari sini ya! --//
//-- Fungsi baru sampai disini jangan hapus bagian di bawah ini --//
} 
// -- fungsi setWebhook taruh dibawah sini ya --//
```
fungsi doPost disini sesuai namanya untuk menghandle post data dari telegram dan bot.handleUpdate disini untuk memverifikasi apakah itu update dari telegram atau tidak.
bot.command() disini sesuai namanya untuk menghandle jika ada pesan `/start` maka bot akan menjawab dengan `Hi,Welcome!`
### Deploy dan setWebhook
Untuk deploy silakan ikuti tutorial [ini](https://developers.google.com/apps-script/guides/web#deploy_a_script_as_a_web_app) dan jangan lupa untuk bagian **Who has access to the app** jadikan ke **Anyone, even anonymous**.
Untuk setwebhook silakan simak tutorial dibawah.
```javascript
function setWebhook(){  
  let res = bot.setWebhook('URL_HASIL_DEPLOY') 
  Logger.log(res)
};
```
ganti `URL_HASIL_DEPLOY`  dengan url aplikasi kamu (url ini di dapat dari proses deploy sebagai aplikasi web.) kemudian jalankan fungsi setWebhook tersebut sekali saja. cek log (ctrl + enter) apakah hasilnya `true` atau `false`
jika hasilnya true maka proses setWebhook sudah selesai. kamu boleh menghapus bagian ini. silakan coba bot kamu dengan mengirimkan pesan `/start` kalau bot menjawab berarti kamu udah berhasil membuat bot.

### Catatan
- Untuk setiap perubahan yang kamu lakukan (misalnya kamu menambahkan fitur kebot) kamu harus melakukan deploy dan jika ada pilihan versi pilih ke new.
- pastikan Library sudah terinstall.
- Dokumentasi Library ada di [sini](https://butthx.glitch.me/b?q=telegram-bot-api-library)
- Jika ada bug/error silakan diskusikan ke [grup](https://t.me/butthxdiscuss) kami.

### Bikin bot
1. Pergi ke [botFather](https://t.me/BotFather) kemudian klik /start
2. kirim pesan `/newbot` ke [botFatherer](https://t.me/BotFather)
3. kemudian kamu akan mendapatkan pesan seperti ini 

> `Alright, a new bot. How are we going to call it? Please choose a name for your bot.`

4. kirimkan sebuah pesan ke [botFather](https://t.me/BotFather) untuk memberikan nama bot kamu. misal disini saya memberikan nama `samplebot` dan kamu akan mendapatkan pesan seperti ini   

> `Good. Now let's choose a username for your bot. It must end in bot. Like this, for example: TetrisBot or tetris_bot.`  

5. Disni [botFather](https://t.me/BotFather) meminta kamu untuk memberikan username untuk bot kamu. Username ini digunakan untuk memudahkan mencari bot kamu. misal disini saya memberikan username `samplebot` maka kamu akan mendapatkan pesan seperti ini   

> `Done! Congratulations on your new bot. You will find it at t.me/samplebot. You can now add a description, about section and profile picture for your bot, see /help for a list of commands. By the way, when you've finished creating your cool bot, ping our Bot Support if you want a better username for it. Just make sure the bot is fully operational before you do this.
see this token to access the HTTP API:
1234567890:AABCDe-fgHIj88_klMNOPqrs0BtUvW_xYZa
Keep your token secure and store it safely, it can be used by anyone to control your bot.
or a description of the Bot API, see this page: https://core.telegram.org/bots/api`

Jika kamu mendapatkan pesan seperti itu maka bot berhasil dibuat dan bagian ini merupakan yang dimaksud dari token bot

> `1234567890:AABCDe-fgHIj88_klMNOPqrs0BtUvW_xYZa` 

Token bot ini bersifat rahasia jadi kamu harus menjaganya. jika sudah terlanjur dibagikan dengan orang lain segera revoke dengan mengirimkan pesan `/revoke` kemudian kamu pilih username bot kamu. jika kamu mendapatkan pesan seperti ini :

> `Sorry, this username is already taken. Please try something different.`

itu artinya username bot kamu udah ada yang pakai. silahkan kirim username lain sampai mendapatkan pesan `Done!...`  
  
[Materi Selanjutnya - Membuat Fitur Report](https://github.com/Bikin-Bot/BotSederhana/wiki/Membuat-Fitur-Report)