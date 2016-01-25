### A. 수집할 RSS 의 Seed URL 을 저장  

```
CREATE TABLE RssUrl (
  `url_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `vander` char(1) NOT NULL DEFAULT '0',
  `url` varchar(1024) NOT NULL,`
  PRIMARY KEY (`url_id`)
)
```