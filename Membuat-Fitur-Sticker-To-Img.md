Hai. Bagaimana kabarmu? semoga kamu baik baik saja.
Kali ini kita akan membuat command `/toimg`.
Pastikan kamu telah mengikuti materi [Hi bot](https://github.com/Bikin-Bot/BotSederhana/wiki/Hi-Bot) ya. Karena semua materi berhubungan dengan materi tersebut.

### Membuat fungsi convert
Jika kamu menggunakan library versi `6` : 
```javascript
function fileUrl(file_id){
  var id = bot.getFile(file_id)
  var result = id.file_path
  var url = bot.getFileLink(result)
  return url
}
```
Jika kamu menggunakan library versi `8` keatas kamu bisa langsung seperti ini : 
```javascript
function fileUrl(file_id){
  let url = bot.getPathFileLink(file_id)
  return url
}
```
Fungsi ini bisa kamu taruh diluar fungsi doPost atau kamu taruh di file script tersendiri.
  
### Membuat Command
Taruh fungsi ini di dalam fungsi doPost lebih tepatnya dibawah tulisan `//-- mulai dari sini ya! --//`
```javascript
bot.command('toimg', (res)=>{
//Penyederhanaan variable
  var msg = res.message
//Pengaplikasian
  if(msg.reply_to_message.sticker){
    var fileId = msg.reply_to_message.sticker.file_id // Ambil file_id sticker
    var url = fileUrl(fileId) // Ambil url menggunakan fungsi yang kita buat tadi
    var gambar = UrlFetchApp.fetch(url).getBlob().setName('NamaBebas.jpg')//Jadikan url tadi gambar blob, pastikan isi .jpg akhirnya (rekomendasi dari saya)
    bot.replyPhoto(gambar)
  }
})
```
Oke kamu sudah berhasil membuat fitur sticker to img.

### Catatan 
- Penggunaan getFileLink untuk mengubah sticker
- Dari contoh penggunaannya diharapkan agar bisa lebih dikembangkan
- File link berisi token bot kalian jadi lebih baik tidak mengirim file_link ini! Kalo ngirim file_pathnya aja boleh sih:)
- Pastikan kalian memasang libnya di v8 atau yang lebih tinggi (Mendukung)

[Materi Sebelumnya - Membuat Fitur Report](https://github.com/Bikin-Bot/BotSederhana/wiki/Membuat-Fitur-Report)    
[Materi Berikutnya - Membuat Fitur Broadcast](https://github.com/Bikin-Bot/BotSederhana/wiki/Membuat-Fitur-Broadcast)