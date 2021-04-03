Hai, Bagaimana kabar kalian? semoga baik baik saja. Kali ini kita akan membuat command `/broadcast`.   
Sebelum memulai materi ini pastikan kalian sudah menambahkan library miniSheetdb bang hasan. Id library nya `1NLQhvkXR9BHzlLELujjwFuEwY9rKaSPGZdE9Fqlfuccza0T4Fe3n5kXk`. Dan kalian telah mengikuti materi [Hi bot](https://github.com/Bikin-Bot/BotSederhana/wiki/Hi-Bot).
  
Difficulty level : **`Medium`**
  
### Membuat Variable
`var db = new miniSheetDB.init('Id Spreadsheet kamu','nama sheet kamu')`  
Taruh variable ini dibawah `var bot = ...`  
### Membuat Fungsi SaveUser
Fungsi ini kita butuhkan untuk menyimpan data di Spreadsheet.  
```javascript
function saveUser(update){
 let userID = update.message.chat.id || update.callback_query.message.chat.id || update.edited_message.chat.id;
 let range = db.has(userID) // kita cek apakah id user ada atau tidak.
 if(!range){ //jika belum ada maka kita tambahin
  let row = db.sheet.getLastRow() + 1 // kita ambil baris terakhir
  let f = db.setValue('A'+row,userID) // 'A'+row disini diartikan sebagai 'A2' baris ke 2 kolom pertama(A)
 }
 return
}
```
**db.has(userID)** disini kita butuhkan untuk mengecek apakah user tersebut sudah di simpan atau belum kalau belum disimpan maka kita akan menyimpannya.   
**if(!range)** karena result dari **db.has(userID)** adalah _boolean_ maka tanda seru disini **!** di artikan sebagai **tidak** dalam bahasa manusia dibaca : **jika tidak benar(false)**

### Membuat Fungsi Broadcast 
```javascript
function broadcast(text,entities){ //entities disini di butuhkan untuk memformat text jika pesannya mengandung text bold maka akan ke format otomatis. 
 let sender = 0 // jika bot sudah mengirim pesan ke 20 orang maka bot akan sleep untuk 2 detik.
 let success = 0 //pesan yang berhasil dikirim
 let failed = 0 //pesan yang gagal dikirim
 let data = db.getAll() // mengambil semua data user
 data.shift() // menghapus data pertama [id]
 let amount = data.length // banyak user
 bot.build.loop(amount,(i)=>{ // looping kirim pesan 
    let user = data[i][0]
    sender ++ // angka sender akan naik seiring loopiny
    if(sender >= 20){ // jika sender lebih dari 20 atau sama dengan 20
     sender = 0 //kita reset lagi hitungan sender nya
     Utilities.sleep(2000) // jeda 2 detik
     try{ //lanjut broadcast
       bot.sendMessage(user,text,{entities:entities})
       success ++ // berhasil ++
     }catch (error){
       failed ++ // gagal ++
     }
   }else{ // jika sender kurang dari 20
     try{ //broadcast pesan
      bot.sendMessage(user,text,{entities:entities})
      success ++ // berhasil ++
     }catch(error){
      failed ++ // gagal ++
    }
   }
 }) //jika broadcast sudah selesai maka di akhiri dengan mengirim pesan :
 return bot.replyToMessage("Successfully send to "+success+" people,failed to "+failed+" people")
}
```
Kedua fungsi di atas dapat ditaruh di luar fungsi doPost atau di taruh di file script terpisah.
  
### Membuat Command
Taruh fungsi ini di dalam fungsi doPost lebih tepatnya dibawah tulisan `//-- mulai dari sini ya! --//`  
```javascript
saveUser(bot.update)
bot.cmd(["broadcast","announcement"],(res)=>{ // command /broadcast atau /announcement akan di eksekusi
     let adminId = 1234567890 // id admin (id kamu)
     if(res.message.from.id == adminId){ // jika admin
      if(!res.message.reply_to_message){ // jika tidak reply pesan
       return bot.replyToMessage("Please reply message") // maka bot akan mengirimkan pesan
      } // jika reply pesan maka bot akan melakukan broadcast pesan
     return broadcast(res.message.reply_to_message.text,res.message.reply_to_message.entities)
    }
  })
```
Ganti value dari adminId dengan id kamu
### Catatan
- Pastikan Library miniSheetdb bang hasan sudah terinstal
- Pastikan Library butthx sudah terinstal dan versi terbaru
- Pastikan kolom A baris ke 1 sudah di isi dengan `userid` untuk mencegah error
- bugs? silakan join [grup diskusi](https://t.me/butthxdiscuss) untuk mendapatkan bantuan.
