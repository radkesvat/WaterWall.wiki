<div dir="rtl">

این روش برای مستقیم هست و نیاز به سرور ایران نداره ؛ باهاش میتونید کانفیگ تروجان بسازید ولی خوب این با تروجانی که روی هسته های دیگه میسازید فرق خواهد کرد

شما درحال حاضرنیازی به تغییر سمت کلاینت ندارید ؛ روی تمام برنامه های v2ray اجرا میشه

و در عین حال تغییراتش همینطور پیش میرن تا هم روی ایرانسل و هم روی همراه به هیچ وجه فیلتر نشه

درحال حاضر مهم ترین تغییرش این بوده که جولوی tls in tls مقاوم شده و با trojan-killer دیتکت نمیشه

دوستانی که میخوان تست کنن با اجرای این کانفیگ در سرور خارج ؛ روی پورت ۴۴۳ میتونن اجرا کنن

کلا یه اکانت تروجان  فرض شده با رمز 1234

وضعیت فیلترینگ:

اخرین تغییرات به مدت 4 روز و خورده ای هست که روی سرور با حدود ۲۰۰ کاربر تست میشه 

کانفیگ به روش های مختلف پخش شده و در شهر های متخلف روی اپراتور های مختلف در حال استفاده است و در حال حاضر روزی حدودا 300 گیگابایت ترانسفر انجام میده (150 دانلود 150 اپلود)

مجموع ترافیک منتقل شده تا کنون 1200 گیگابایت

سرور خارج والتر بوده ؛ کانفیگ تا امروز 28 فروردین روی ایرانسل و همراه اول و مخابرات بدون اختلال کار میکنه

ایپی سرور هم ۲ بار تعویض شده به خاطر اینکه سرور ۱ ترا حجم رایگان داشته و همچنین فرضیه فیلتر نشدن به خاطر ایپی شانسی و خیلی تمیز رد میشه به این علت

این درحالیه که یه کانفیگ تروجان عادی هم قبلا تست کردیم و روی همراه اول و مخابرات یک روزه فیلتر شد

* اپدیت

بعد از حدود ۲ هفته استفاده شدید که هرروز ۱ ترا مجموع ترافیکش میشد ؛ کانفیگ تروجان رو به یه هسته تروجان گو منتقل کردیم برای اینکه ببینیم 

فیلتر نشدنش شانسی هست  یا اینکه واقعا کد درست عمل کرده ؛ بعد از حدود ۴ ساعت روی همراه و مخابرات کامل فیلتر شد ولی ایرانسل مشکلی پیش نیومد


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
                "fallback":"my-tls-fallback",
                "fallback-intence-delay":200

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

