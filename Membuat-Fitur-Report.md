Hai. Bagaimana kabarmu? semoga kamu baik baik saja.   
Kali ini kita akan membuat command `/report` seperti bot yang ada di grup grup telegram.  
Pastikan kamu telah mengikuti materi [Hi bot](https://github.com/Bikin-Bot/BotSederhana/wiki/Hi-Bot) ya. Karena semua materi berhubungan dengan materi tersebut.  

### Membuat Fungsi Report
```javascript
let admin = bot.getChatAdministrators(res.message.chat.id)
```
Fungsi diatas untuk mendapatkan daftar admin di grup tersebut. hasil dari fungsi di atas berupa array `[]`  
Kita bikin variable untuk mendefinisikan mention admin. Variabel di javascript bisa berupa let,const,atau var.
```javascript
let admintag = ''
```
kita definisikan bahwa awalnya adalah null. Langkah selanjutnya adalah mengubah array (hasil dari admin) menjadi text mention. kita gunakan fungsi for loop di javascript
```javascript
for(let i = 0; i < admin.length; i++){
  if(admin[i].user.id !== bot.botInfo.id){ //id bot tidak akan masuk ke mention
    admintag += `<a href='tg://user?id=${admin[i].user.id}'>&#x200b;</a>` //membuat mention dengan unicode
  }
```
### Membuat Command Report
Taruh fungsi ini dibagian [doPost](#example) setelah tulisan `//-- mulai dari sini ya --//`
```javascript
bot.command('report',(res)=>{
 let admin = bot.getChatAdministrators(res.message.chat.id) //mendapatkan data admin di chat tersebut. 
 let admintag = '' //mendefinisikan mention admin
 for(let i = 0; i < admin.length; i++){
  if(admin[i].user.id !== bot.botInfo.id){ //id bot tidak akan masuk ke mention
    admintag += `<a href='tg://user?id=${admin[i].user.id}'>&#x200b;</a>` //membuat mention dengan unicode
  }
 }
 bot.replyToUser(`Dilaporkan!${admintag}`,{parse_mode:'HTML'}) //mengirim pesan.
})
```
Oke kamu telah berhasil membuat fitur report silakan bikin deploy baru dan kirim pesan `report` ke bot kamu. Pastikan kamu ngirimnya ke grup yang ada bot kamu ya jangan di private biar ga error.

### Example
```javascript
function doPost(e){
  bot.handleUpdate(e)
  bot.command('start',(res)=>{
    bot.reply('Hi,Welcome!')
  })
  //-- Tambahan fungsi/fitur baru taruh di bawah sini --//
    //-- mulai dari sini ya! --//
bot.command('report',(res)=>{
 let admin = bot.getChatAdministrators(res.message.chat.id) //mendapatkan data admin di chat tersebut. 
 let admintag = '' //mendefinisikan mention admin
 for(let i = 0; i < admin.length; i++){
  if(admin[i].user.id !== bot.botInfo.id){ //id bot tidak akan masuk ke mention
    admintag += `<a href='tg://user?id=${admin[i].user.id}'>&#x200b;</a>` //membuat mention dengan unicode
  }
 }
bot.replyToUser(`Dilaporkan!${admintag}`,{parse_mode:'HTML'}) //mengirim pesan.
})
//-- Fungsi baru sampai disini jangan hapus bagian di bawah ini --//
}
```  
  
[Materi Sebelumnya - Hi Bot](https://github.com/Bikin-Bot/BotSederhana/wiki/Hi-Bot)   
[Materi Berikutnya - Membuat Fitur Sticker To Img](https://github.com/Bikin-Bot/BotSederhana/wiki/Membuat-Fitur-Sticker-To-Img)