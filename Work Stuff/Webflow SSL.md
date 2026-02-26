David Terry:
Hey, everyone! We have a dev from Coviance with some questions about Webflow SSL certs & redirects. Hoping we can help provide him some answers @here?

1.  Want to confirm that Enterprise Edition of webflow is required for Webflow managed SSL Certs.
2.  Can we upload a “Custom” cert (aka cert generated elsewhere) with our currrent license? or are we literally unable to do SSL on our current license?
3.  If we upgrade to enterprise and use Webflow managed certs, can we ensure that webflow does _not_ create a wildcard cert?
4.  What is the current plan for redirects from old URLs such as [lenderclose.com/news](http://lenderclose.com/news) to covariance URLs?
5. 
Joshua Mogan: 
1.  I'm not that familiar with webflow, but this article from them seems to say that enterprise level is what enables custom SSL certs. [https://webflow.com/blog/ssl-certificate](https://webflow.com/blog/ssl-certificate)
2.  This page doesn't say anything about levels required for SSL [https://webflow.com/feature/ssl](https://webflow.com/feature/ssl)
3.  I don't know about that, it might be worth asking support, but those are more expensive, so my guess would be that isn't what they'd do.
4.  I have no idea, but that is typically a function provided by developers in conjunction with marketing. I can help direct either a developer or whoever is managing the site in MWI to set that up or we could ask about a 1/4 ETR dev for a month to do it. Might ask Austin or sales about that.

My Research:
1. To [enable an SSL connection](https://webflow.com/feature/ssl) for your Webflow site, simply toggle “Enable SSL” under the hosting tab of your site settings, and we’ll auto-generate an SSL certificate.
	![](https://assets-global.website-files.com/6009ec8cda7f305645c9d91b/6319f678530c1a8e2c3da2c0_uoF87qbz2M1T5tRUpydZs1aLLuauJI86e0fUFdYkAGryW1vMbMUK8l2Jm3AUsVHZ2-cDs0pfr0IXqJYmHo2168Xj3KoWQc_hyaFRyPcu3Wrih0hFjRV3m1Nl6Zd1xl1NekAdqecWe35pAn7uvSlUf6sQnm4i4h-IaLcHeemgyuEcEyIJba1tpNe3gg.png)

2. As an enterprise client, you can also [upload a custom SSL certificate](https://university.webflow.com/lesson/ssl-hosting) to enable an encrypted connection. Secure your project from the get-go to prevent unsavory cyber-surprises after publishing your website.
3. Wildcard SSL certificates
	A wildcard SSL certificate covers one domain name plus an unlimited number of subdomains (current and future ones). In other words, you’ll get an HTTPS and a padlock displayed for:
	-   website.com 
	-   blog.website.com 
	-   login.website.com 
	-   Any other subdomain you create 
	You can get wildcard certificates for domain validated (DV) and organization validated (OV)  levels of validation, but not extended validation certificates (EV).
4. redirectss:
	https://university.webflow.com/lesson/set-301-redirects-to-maintain-seo-ranking#:~:text=Permanently%20redirect%20old%20pages%20or,%2Fnew%2Durl%2Fstructure
	https://discourse.webflow.com/t/redirect-old-url-to-new-url-in-webflow/179472