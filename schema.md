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

### C. RSS 에 링크된 본문의 데이터를 수집

```
CREATE TABLE `RssText` (
  `rss_id` int(11) unsigned NOT NULL,
  `content` text,
  `is_token` char(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`rss_id`),
  KEY `text_token_idx` (`is_token`),
  CONSTRAINT `rsstext_ibfk_1` FOREIGN KEY (`rss_id`) REFERENCES `RssData` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8

```


### D. 제목 형태소 분석 term 저장

```
CREATE TABLE `tokenTitle` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `rss_id` int(11) unsigned NOT NULL,
  `term` text,
  PRIMARY KEY (`id`),
  KEY `rss_id` (`rss_id`),
  CONSTRAINT `tokentitle_ibfk_1` FOREIGN KEY (`rss_id`) REFERENCES `RssData` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB  DEFAULT CHARSET=utf8

```



### E. 요약내용 형태소 분석 term 저장

```
CREATE TABLE `tokenContent` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `rss_id` int(11) unsigned NOT NULL,
  `term` text,
  PRIMARY KEY (`id`),
  KEY `rss_id` (`rss_id`),
  CONSTRAINT `tokencontent_ibfk_1` FOREIGN KEY (`rss_id`) REFERENCES `RssData` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### F. term index 저장 

```

CREATE TABLE keyword_index
(
  id int(10) unsigned NOT NULL AUTO_INCREMENT, 
  term text,
  PRIMARY KEY(id)
)


```


### G. 관련 문서 저장 테이블 

```

CREATE TABLE ralated_doc
(
  rss_id int(11) unsigned NOT NULL,
  doc_id int(11) unsigned NOT NULL,
  PRIMARY KEY(rss_id, doc_id)
)

```