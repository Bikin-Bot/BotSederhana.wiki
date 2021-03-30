oke kali ini kita akan belajar cara menghandle callback data yang ada di dalam inline keyboard button.  
Contoh inline keyboard :  
![contoh inline keyboard](https://drive.google.com/uc?id=1UDE4kNc8nDzseqOTbgilLPISqBY8qj5J)
### JSON dari callback query
```javascript
{
  "update_id": 783928896,
  "callback_query": {
    "id": "6185527795319314976",
    "from": {
      "id": 1234567890,
      "is_bot": false,
      "first_name": "first name kamu",
      "username": "username kamu",
      "language_code": "id"
    },
    "message": {
      "message_id": 2676,
      "from": {
        "id": 1234567890,
        "is_bot": true,
        "first_name": "nama bot kamu",
        "username": "username bot kamu"
      },
      "chat": {
        "id": 1234567890,
        "first_name": "first name kamu",
        "username": "username kamu",
        "type": "private"
      },
      "date": 1617085802,
      "text": "ini contoh",
      "reply_markup": {
        "inline_keyboard": [
          [
            {
              "text": "tombol",
              "callback_data": "callback data"
            }
          ]
        ]
      }
    },
    "chat_instance": "2881569442968353424",
    "data": "callback data"
  }
}
```
### Handle dengan Shortcut
di library saya sudah menyediakan shortcut untuk menghandle callback data. 
```javascript
bot.cb("callback data",(res)=>{
  bot.editText("tombol di klik") // akan merubah pesan dari "ini contoh" menjadi "tombol di klik"
})
```
atau bisa juga menggunakan regex
```javascript
bot.cb(/callback data/i,(res,exec)=>{
  bot.editText("tombol di klik") // akan merubah pesan dari "ini contoh" menjadi "tombol di klik"
})
```

### menggunakan bot.on
```javascript
bot.on("callbackQuery",(res)=>{
 let data = res.callback_query.data
 if(/callback data/i.exec(data)){
   return bot.editText("tombol di klik") // akan merubah pesan dari "ini contoh" menjadi "tombol di klik"
 }
})
```
### Detect dari bot.update
```javascript
function doPost (e){
 let update = bot.handleUpdate(e)
 if(update){
   return running(bot.update) //nama fungsi boleh bebas
 }
}

function running(update){ //nama fungsi boleh bebas
 if(update.callback_query){
  let data = res.callback_query.data
  if(/callback data/i.exec(data)){
    return bot.editText("tombol di klik") // akan merubah pesan dari "ini contoh" menjadi "tombol di klik"
  }
 }
} 
```
Untuk debug silakan gabung ke grup dan kirimkan kode ini untuk memulai debug..
```javascript
/debug 
saveCallback('callback data','bot.editText("Tombol Hai di Klik")')
bot.reply("ini contoh",{
  reply_markup : {
   inline_keyboard : [[{
      text : "tombol",
      callback_data : "callback data"
   }]]
 }
})
```
Untuk menjaga agar kode debug tidak error. sebaiknya copas dari [sini](https://del.dog/raw/zunucrifel)