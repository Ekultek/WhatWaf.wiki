# Proof of Concept

### Identifying the WAF

WAF identification is pretty standard when it comes to whatwaf, I passed the following arguments to get this done: `--ra -t 45 --skip`

<img width="1417" alt="wafidentification" src="https://user-images.githubusercontent.com/14183473/52439147-7249f080-2ae0-11e9-8451-6533bf24da67.png">

### Finding bypasses for WAF's

Finding bypasses is a little more complicated since there is no _exact_ way to determine a bypass without trying thousands of different methods over and over again in different ways. For the sake of simplicity and in the spirt of _KISS_ I decided to go with basic bypass tests. Of course the program allows you to encode any payloads into encodings of your choice and as many encodings as you want as you want. As an example for bypasses you can see [here](https://github.com/Ekultek/WhatWaf/blob/master/.github/README2.md#proof-of-concept). Once you have determined that a technique is working you can use the encoding arguments to create encoded payloads, view the cached payloads, and list tamper scripts:

Creating encoded payloads, for this payload I used `-e "SELECT * FROM information_schema.tables WHERE id LIKE '10'" content.tampers.space2plus content.tampers.randomtabify content.tampers.randomcase content.tampers.randomcomments`:

<img width="784" alt="encodedpayloads" src="https://user-images.githubusercontent.com/14183473/52439812-184a2a80-2ae2-11e9-8339-89d340a9dee4.png">

Viewing payloads that have already been tampered so that you can use them again when the time comes is also possible. For this all you have to do is pass the `-vC` argument:

<img width="1563" alt="viewingcachedpayloads" src="https://user-images.githubusercontent.com/14183473/52439910-52b3c780-2ae2-11e9-8106-61599a6e8ce0.png">


