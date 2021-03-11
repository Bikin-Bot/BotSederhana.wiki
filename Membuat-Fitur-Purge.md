### Membuat Command
```javascript
bot.cmd('purge',(res)=>{
let msg_id = res.message.reply_to_message.message_id //message_id awal
let msg_now = res.message.message_id //message_id akhir
let count = Math.abs(msg_now - msg_id ) //selisih dari awal dan akhir
// looping
bot.build.loop(count,(i)=>{
  msg_id ++
  try{
 bot.deleteMessage(res.message.chat.id,msg_id)
  }catch(error){
  }
})
bot.deleteMessage(res.message.chat.id,msg_now) // delete message akhir
},true)
```
