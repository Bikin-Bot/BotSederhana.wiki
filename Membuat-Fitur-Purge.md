Hai bagaimana kabar kalian semoga kalian baik baik saja. Kali ini kita akan membuat command `/purge` pastikan kalian telah mengikuti materi [Hi Bot](https://github.com/Bikin-Bot/BotSederhana/wiki/Hi-Bot)
### Mendapatkan Selisih
untuk mendapatkan selisih kita gunakan `Math.abs()`
```javascript
let msg_id = res.message.reply_to_message.message_id //message_id awal
let msg_now = res.message.message_id //message_id akhir
let count = Math.abs(msg_now - msg_id ) //selisih dari awal dan akhir
```
### Looping
untuk lebih mudah kita gunakan bot.build.loop tapi kalian juga bisa menggunakan for loop kok

```javascript
let msg_id = res.message.reply_to_message.message_id //message_id awal
let msg_now = res.message.message_id //message_id akhir
let count = Math.abs(msg_now - msg_id ) //selisih dari awal dan akhir
 bot.deleteMessage(res.message.chat.id,res.message.reply_to_message.message_id) // delete message awal
bot.build.loop(count,(i)=>{
  msg_id ++
  try{
 bot.deleteMessage(res.message.chat.id,msg_id)
  }catch(error){
  }
})
```
### Membuat Command
```javascript
bot.cmd('purge',(res)=>{
// jika user tidak membalas pesan : 
if(!res.message.reply_to_message){
 return bot.replyToMessage('please reply a message')
} 
// Jika pengguna membalas pesan : 
let msg_id = res.message.reply_to_message.message_id //message_id awal
let msg_now = res.message.message_id //message_id akhir
let count = Math.abs(msg_now - msg_id ) //selisih dari awal dan akhir
 bot.deleteMessage(res.message.chat.id,res.message.reply_to_message.message_id) // delete message awal

// looping
bot.build.loop(count,(i)=>{
  msg_id ++
  try{
 bot.deleteMessage(res.message.chat.id,msg_id)
  }catch(error){
  }
})
return bot.deleteMessage(res.message.chat.id,msg_now) // delete message akhir
},true)
```
Fungsi try catch disini untuk mencegah agar bot tidak berhenti saat error.

### Catatan
- Pastikan Library butthx sudah terinstal dan versi terbaru
- bugs? silakan join [grup diskusi](https://t.me/butthxdiscuss) untuk mendapatkan bantuan.
