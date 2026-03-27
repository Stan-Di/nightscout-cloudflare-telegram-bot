# Free Cloudflare Workers Telegram bot for built-in Nightscout Maker

### Steps to reproduce
1) Open https://dash.cloudflare.com/ -> Build -> Worker & Pages -> Create application 
2) I am deploy Hello World, in next step you need to select an address like tg.your-name.workers.dev and deploy it
3) Press button "Edit code"
4) add code
```
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const TELEGRAM_TOKEN = "YOUR_TOKEN"; //Token from @BotFather
     if (url.pathname === '/webhook') {
      if (request.method === 'POST') {
        const body = await request.json();
        if (body.message && body.message.text) {
          const chatId = body.message.chat.id;
          const text = body.message.text;
          if (text === '/start') {
            await fetch(`https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage`, {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify({
                chat_id: chatId,
                text: `Your Maker key\n\n<code>MAKER_KEY="${body.message.chat.id}tg" </code>`,
                parse_mode: "HTML"
              })
            });
          }
        }
        
        return new Response('OK', { status: 200 });
      }
    }
    if (url.pathname === '/trigger/ns-event/with/key/') {
    const id = url.searchParams.get("id");
    const userid = id.slice(0, -2);
    const value1 = url.searchParams.get("value1");
    const value2 = url.searchParams.get("value2");
    const value3 = url.searchParams.get("value3");
    const path = url.pathname;

    if (id) {
      return new Response(`Id is ${userid || 'unknown'} Value1 is ${value1 || 'unknown'} Value2 is ${value2 || 'unknown'} Value3 is ${value3 || 'unknown'} Path is ${path || 'unknown'}`),
      await fetch(`https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          chat_id: userid,
          text: `<b>${value1 || ''} </b>\n ${value2 || ''} \n${value3 || ''}`,
          parse_mode: "HTML"
        })
      });
    }

  }
     

  },
};
```

Where YOUR_TOKEN is your token from @BotFather in Telegram

Open in browser link https://api.telegram.org/bot{YOUR_TOKEN}/setWebhook?url=https://tg.your-name.workers.dev to set Webhook

Save and deploy it

5) in Nightscout code you must edit file lib/plugins/maker.js in line 109 to
```
   var url = 'https://tg.your-name.workers.dev/trigger/' + eventName + '/with/key/' + key + maker.valuesToQuery(event);
```

6) Send your bot message /start and you will receive message like
   Your Maker key MAKER_KEY=1234567890123tg
8) Edit Nigthscout ENV - https://github.com/nightscout/cgm-remote-monitor?tab=readme-ov-file#ifttt-maker
  MAKER_KEY=1234567890123tg
