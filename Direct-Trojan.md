<div dir="rtl">

این روش برای مستقیم هست و نیاز به سرور ایران نداره ؛ باهاش میتونید کانفیگ تروجان بسازید ولی خوب این با تروجانی که روی هسته های دیگه میسازید فرق خواهد کرد

شما درحال حاضرنیازی به تغییر سمت کلاینت ندارید ؛ روی تمام برنامه های v2ray اجرا میشه

و در عین حال تغییراتش همینطور پیش میرن تا هم روی ایرانسل و هم روی همراه به هیچ وجه فیلتر نشه

درحال حاضر مهم ترین تغییرش این بوده که جولوی tls in tls مقاوم شده و با trojan-killer دیتکت نمیشه

دوستانی که میخوان تست کنن با اجرای این کانفیگ در سرور خارج ؛ روی پورت ۴۴۳ میتونن اجرا کنن

کلا یه اکانت تروجان  فرض شده با رمز 1234

وضعیت فیلترینگ:

با توجه به منتشر شدن نسخه 0.7 تست مجدد انجام میشه


- 23 اردیبهشت

کانفیگ دیشب ساعت ۱ شب ساخته شد و برای پخش به مقاصد مختلف ارسال شد

- 25 اردیبهش

 کانفیگ نسخه 0.7 فیلتر شد بعد از ۲ روز و حدود ۲۰۰ گیگ جا به جایی

- 27 اردیبهشت

کانفیگ با نسخه 9 ساخته و پخش شد ؛ چند تا نکته جزیی هم بیشتر رعایت شد و تست ها هم همیشه با دامنه رایگان هستند

- 28 اردیبهشت

این کانفیگ خیلی سریع تر پخش شد و الان ۱۰۰ گیگ اپلود و ۱۰۰ گیگ دانلود داشته و فعلا فیلتر نشده




با توجه به اینکه میدونم اگه کانفیگ رو اینجا بزارم دستی بلاکش میکنند؛ خود کانفیگ رو قرار نمیدم ولی گزارش روزانه اپدیت میشه


دوستان طبق تست هایی که تا کنون زدیم بعد از استفاده امکان فیلتر شدن کاملا هست ؛ و نکات بیشتری نتیجه گیری شد که رعایت بشه تا تست کنیم ببینیم

وضعیت فیلترینگ بعد از این چی میشه ؛ در اپدیت های بعد اضافه میشن



---

</div>

<div dir="rtl">

دقت کنید فایل های سرتیفکیت لازم هستند

و همچنین فالبک http رو بهتره به وبسایت خودتون یا جا های رندوم دیگه بدید

احتمال اینکه این فالبک رو حساس کرده باشن مقداری وجود داره 

پیشنهاد میشه که 
روی کانفیگ کلاینت که میخواید استفاده کنید alpn رو برابر با h2 یا http/1.1 قرار بدید 


</div>

```json
{
    "name": "direct_trojan",
    "nodes": [
        {
            "name": "my-tcp-listener",
            "type": "TcpListener",
            "settings": {
                "address": "0.0.0.0",
                "port": 443,
                "nodelay": true
            },
            "next": "my-ssl-server"
        },
        {
            "name": "my-ssl-server",
            "type": "OpenSSLServer",
            "settings": {
                "anti-tls-in-tls":true,
                "cert-file": "fullchain.pem",
                "key-file": "privkey.pem",
                "alpns": [
                    {
                        "value": "h2",
                        "next": "node->next"
                    },
                    {
                        "value": "http/1.1",
                        "next": "node->next"
                    }
                ],
                "fallback":"my-tls-fallback"

            },
            "next": "my-trojan-auth"
        },
        {
            "name": "my-trojan-auth",
            "type": "TrojanAuthServer",
            "settings": {
                "fallback":"my-trojan-fallback",
                "fallback-intence-delay":200,

                "users": [
                    {
                        "name": "sample_user",
                        "uid": "1234",
                        "enable": true
                    }
                ]
            },
            "next": "my-trojan-socks"
        },
        {
            "name": "my-trojan-socks",
            "type": "TrojanSocksServer",
            "settings": {},
            "next": "my-connector"
        },
        {
            "name": "my-connector",
            "type": "Connector",
            "settings": {
                "nodelay": true,
                "address":"dest_context->address",
                "port":"dest_context->port"
            }
        },
        {
            "name": "my-tls-fallback",
            "type": "TcpConnector",
            "settings": {
                "nodelay": true,
                "address":"demo.nginx.com",
                "port":443
            }
        },
        {
            "name": "my-trojan-fallback",
            "type": "TcpConnector",
            "settings": {
                "nodelay": true,
                "address":"httpforever.com",
                "port":80
            }
        }
    ]
}
```
<div dir="rtl">

توضیحات کامل تر میشه همینطور که پروژه پیش میره ولی تا جایی که میدونم با نگاه کردن به خود json تا حد خیلی خوبی میشه فهمید چی به چیه

</div>

