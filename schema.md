### A. 수집할 RSS 의 Seed URL 을 저장  

```
CREATE TABLE RssUrl (
  `url_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `vander` char(1) NOT NULL DEFAULT '0',
  `url` varchar(1024) NOT NULL,`
  PRIMARY KEY (`url_id`)
)
```

### B. 수집한 RSS DATA 를 저장

```
CREATE TABLE `RssData` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `author` varchar(100) DEFAULT NULL,
  `title` varchar(2000) DEFAULT NULL,
  `link` varchar(500) DEFAULT NULL,
  `pubDate` varchar(100) DEFAULT NULL,
  `content` text,
  `is_token` char(1) NOT NULL DEFAULT '0',
  `url_id` int(11) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `url_id` (`url_id`),
  KEY `data_token_idx` (`is_token`),
  CONSTRAINT `rssdata_ibfk_1` FOREIGN KEY (`url_id`) REFERENCES `RssUrl` (`url_id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8

```