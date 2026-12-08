# HitPay

Bagi menggunakan HitPay sila pastikan anda **sudah cipta** terlebih dahulu **akaun HitPay.**

{% hint style="success" %}
Anda perlu pastikan anda sudah:

* Mempunyai SSM
* Akaun bank semasa
* Lakukan penetapan akaun HitPay anda seperti penambahan maklumat bank dan sebagainya
{% endhint %}

{% hint style="info" %}
**Urusan pengesahan akaun, caj dan wang transaksi** adalah **diuruskan sepenuhnya oleh pihak HitPay**.
{% endhint %}

## Penetapan di HitPay

Untuk lakukan integration payment gateway HitPay dengan Shoppego, anda perlu dapatkan **API Key dan Salt.**\
\
Jika anda masih belum mendaftar akaun HitPay, anda boleh menggunakan link ini:\
[https://dashboard.hit-pay.com/register](https://dashboard.hit-pay.com/register)

### Dapatkan API Key dan Salt

1. Log masuk dalam akaun HitPay anda.

<figure><img src="../../../../.gitbook/assets/shoppego-x-hitpay-dashboard.jpg" alt=""><figcaption></figcaption></figure>

2. Klik pada butang/teks **Developers**

<figure><img src="../../../../.gitbook/assets/shoppego-x-hitpay-dashboard-click-developers.jpg" alt=""><figcaption></figcaption></figure>

3. Kemudian, anda **boleh copy maklumat API key dan Salt akaun HitPay anda untuk digunakan bagi integration di dashboard Shoppego nanti**.&#x20;

<figure><img src="../../../../.gitbook/assets/shoppego-x-hitpay-developers-click-copy-api-key-and-salt.jpg" alt=""><figcaption></figcaption></figure>

## Penetapan di Shoppego

1\. Log masuk ke dalam akaun Shoppego anda.

![](../../../../.gitbook/assets/lCN7aw3FznaFFoOAyya2.jpg)

2\. Klik pada **Settings**

![](../../../../.gitbook/assets/VsK9zs6aZtUfKK1hcCiM.jpg)

3\. Klik pada **Payment options**

![](../../../../.gitbook/assets/CA5qmbxGnMXdjUXh5W4M.jpg)

4\. Jika anda belum aktifkan payment option untuk HitPay. Klik butang **Activate** pada bahagian **Alternative Payments** untuk HitPay. Jika anda sudah aktifkan payment option untuk HitPay klik butang **Edit.**

![](../../../../.gitbook/assets/dashboard-shoppego-payment-options-click-hitpay.jpg)

5\. Seterusnya akan keluar paparan seperti dibawah, anda boleh isi maklumat tersebut :

![](../../../../.gitbook/assets/dashboard-shoppego-hitpay.jpg)

* **Display name at checkout : Masukkan nama payment yang anda inginkan (Contoh HitPay)**
* **API Key : Masukkan API Key yang anda sudah dapatkan di akaun HitPay anda.**
* **Salt : Masukkan maklumat Salt yang anda sudah dapatkan di akaun HitPay anda.**

6\. Setelah selesai pastikan anda sudah klik **Enable** dan klik button **Save**.

{% hint style="info" %}
**Untuk makluman,&#x20;**<mark style="color:red;">**toggle Test mode**</mark>**&#x20;hanya digunakan oleh pihak Developer sahaja. Untuk pengguna Shoppego, sila pastikan anda&#x20;**<mark style="color:red;">**nyah aktifkan**</mark>**&#x20;toggle tersebut.**
{% endhint %}

![](../../../../.gitbook/assets/dashboard-shoppego-hitpay-click-save.jpg)

Setelah **Save** anda boleh membuat percubaan pembelian pada website anda untuk lihat payment option HitPay tersebut semasa checkout untuk penetapan yang anda baru tetapkan sebentar tadi.
