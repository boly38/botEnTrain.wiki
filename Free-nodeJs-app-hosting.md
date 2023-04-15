## object
study online solution with these criteria
- free
- able to start nodeJs app

original issue: [botEnTrain#75](https://github.com/boly38/botEnTrain/issues/75)

## solutions

- render.com : cf. §
- cyclic.sh : cf. §

### Cyclic.sh
- [cyclic](https://app.cyclic.sh/#/join/boly38)

➕ minimalist, simple to use/quickstart, rely on [`npm run start`](https://docs.cyclic.sh/overview/build)

➕ settings & features: customize root path, app subdomain (`https://blablahblah.cyclic.app/`), path basic auth, cron jobs

➕ fast (and small wake up time)

➖ front-end dist must be under root path (relative path with `../` dont work)

➖ dont support websocket ([doc](https://docs.cyclic.sh/troubleshooting/websockets))


#### Cyclic.sh screenshot

![image](https://user-images.githubusercontent.com/3100576/230458340-463757e9-4e68-416d-900d-8177457d3f26.png)
![image](https://user-images.githubusercontent.com/3100576/230459261-a749763a-7c17-4481-a82c-37b01db0dcdb.png)


### Render.com

- official site : [render](https://render.com/)
- [ZinoTrust video](https://twitter.com/ZinoTrust/status/1575386744706547715)
- used by: [botentrain](https://botentrain.onrender.com/)

Pro
- works well, good UI

Con
- sleep/down time



## Archive
Rejected solutions:
- [adaptable.io](https://adaptable.io/pricing) has free price plan : ➖ private repository not accepted
- Oracle cloud [oci](https://www.oracle.com/uk/cloud/free/) : db only
- [qoddi](https://qoddi.com/#pricing) - [howto nodejs](https://devcenter.qoddi.com/node-js/) via procfile : ➖ `To deploy apps please add a form of payment to your account. You will not be charged for free instances.`
- [adaptable.io](https://adaptable.io/) [pricing](https://adaptable.io/pricing) it's not free for private repo
- [vercel](https://vercel.com/) - it seems only frontend is ok : node server [not supported](https://vercel.com/guides/npm-run-start-not-working#no-running-servers)