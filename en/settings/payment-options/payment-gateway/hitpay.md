# HitPay

To use HitPay, please ensure that you have **first created a HitPay account**.

{% hint style="success" %}
You need to make sure you have:

* Has an SSM registration
* Current bank account
* Configure your HitPay account, such as by adding bank details and other information.
{% endhint %}

{% hint style="info" %}
**Account verification, charges, and transaction funds are handled entirely by HitPay.**
{% endhint %}

## Settings in HitPay

To integrate HitPay payment gateway with Shoppego, you need to get **API Key and Salt**.\
\
If you have not yet registered for a HitPay account, you can use this link:\
[https://dashboard.hit-pay.com/register](https://dashboard.hit-pay.com/register)

### Get API Key and Salt

1. Log in to your HitPay account.

<figure><img src="../../../../.gitbook/assets/shoppego-x-hitpay-dashboard.jpg" alt=""><figcaption></figcaption></figure>

2. Click on the **Developers** button/text

<figure><img src="../../../../.gitbook/assets/shoppego-x-hitpay-dashboard-click-developers.jpg" alt=""><figcaption></figcaption></figure>

3. Next, you can **copy the API key and Salt information from your HitPay account to use for the integration within the Shoppego dashboard**.

<figure><img src="../../../../.gitbook/assets/shoppego-x-hitpay-developers-click-copy-api-key-and-salt.jpg" alt=""><figcaption></figcaption></figure>

## Settings on Shoppego

1\. Log in to your Shoppego account.

![](../../../../.gitbook/assets/lCN7aw3FznaFFoOAyya2.jpg)

2\. Click on **Settings**

![](../../../../.gitbook/assets/VsK9zs6aZtUfKK1hcCiM.jpg)

3\. Click on **Payment options**

![](../../../../.gitbook/assets/CA5qmbxGnMXdjUXh5W4M.jpg)

4\. If you have not yet activated the payment option for HitPay, click the '**Activate**' button under the '**Alternative Payments**' section for HitPay. If you have already activated the payment option for HitPay, click the '**Edit**' button.

![](../../../../.gitbook/assets/dashboard-shoppego-payment-options-click-hitpay.jpg)

5\. Next, a display like the one below will appear; you may enter the required information:

![](../../../../.gitbook/assets/dashboard-shoppego-hitpay.jpg)

* **Display name at checkout : Enter the name of the payment you want (Example HitPay)**
* **API Key : Enter the API Key that you have obtained from your HitPay account.**
* **Salt : Enter the Salt information that you have obtained from your HitPay account.**

6\. After finishing, make sure you have clicked **Enable** and click the **Save** button.

{% hint style="info" %}
**Please note that the '**<mark style="color:$danger;">**Test mode**</mark>**' toggle is intended for use by developers only. Shoppego users should ensure that this toggle is&#x20;**<mark style="color:$danger;">**disabled**</mark>**.**
{% endhint %}

![](../../../../.gitbook/assets/dashboard-shoppego-hitpay-click-save.jpg)

Once you have **saved**, you can perform a test purchase on your website to see the HitPay payment option at checkout, reflecting the settings you just configured.
