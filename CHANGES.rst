Changes
=======

ScrapyRT 0.19.0 (unreleased)
----------------------------

-   Added a ``max_items`` API parameter to stop the crawl once a given number
    of items has been scraped.

-   Spider names that would place the spider log directory outside
    ``LOG_DIR`` (such as ``../name``) or in a subdirectory of it are now
    rejected with a 400 error before any directory is created.

ScrapyRT 0.18.1 (2026-06-29)
----------------------------

-   Fixed a ``ModuleNotFoundError`` for ``scrapy.webservice`` on startup with
    Scrapy 2.15.0+, by removing the reference to that long-gone extension from
    the default ScrapyRT settings.

ScrapyRT 0.18.0 (2026-03-20)
----------------------------

-   You can now use the settings module of your Scrapy project to configure
    ScrapyRT settings.

-   Documented the ``SPIDER_LOG_FILE_TIMEFORMAT`` and ``TWISTED_REACTOR``
    settings.

-   Cleaned up the files packaged in the source distribution.

ScrapyRT 0.17.0 (2025-07-28)
----------------------------

-   Added support for Scrapy 2.13+.

-   Lowered the minimum required Scrapy version from 2.10 to 2.7.

-   The ``start_requests`` API parameter is deprecated in favor of a new
    ``spider_start`` API parameter.

    Same with the corresponding ``__init__`` parameter and attribute of the
    ``CrawlManager`` class.


ScrapyRT 0.16 (2023-02-14)
--------------------------

- errback method for spider made configurable, errback for spiders will default
  to None instead of parse


ScrapyRT 0.12 (2021-03-08)
--------------------------

- added crawl arguments for API
- removed Python 2 support
- added Python 3.9 support
- docs clean up
- removed superfluous requirements (demjson, six)
- fixed API crash when spider returns bytes in items output
- updated unit tests
- development improvements, moved from Travis to Github Workflows
