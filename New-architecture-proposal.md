![](https://www.planttext.com/api/plantuml/img/ZP9DJyCm38Rl-HLMxpkmtNP0qoYC2wZGmZHD7BBLhQ9soPIaj0ZjlvEFTcl7XZX4ij_7ZkquXCoKfb9NkvAGzLoAMg7y0AfWusr2zdHRq1mXY55-eWpWcm2iNz7O2Y6Ielbo2SfXonvOgQNWJisyRUKd8RKFtLdBIZ5IsK1c0ZGWJts6zOYXRGSmIaNDHxTjWIay9aaK6-xz8suhUMvmwn-vAtgLkgejFVI6NWfPc47zr4UrTkgDLm62XH1vYN3FSyOn66ZlB4LnaJnZhOPW9Qgasg1vYauy_Auwxgf245RRmfw5wANqGOWPuqmpC-WmOCaAjiUKqGjwIZNzkuN9gOKvu_dP7IlAKspEn9UQkXsVRhLBS8llLj0-wXJUmXY4XEGkkX8p_aVCP11ZTpepFyp-yny0)

---

<!--
Image source: https://www.planttext.com/ (see https://plantuml.com/)

@startuml

[Browser] as browser

package "Server" {
  [Reverse Proxy] as server
  [Filtron] as filtron
  [Morty] as morty
  [Searx front end] as front

  browser -down-> server: HTTPS
  server -down-> filtron: HTTP
  filtron -down-> morty: HTTP
  filtron -down-> front: HTTP
}

package "Workers" {
  package "worker1" {
    "Google Engine"
    "Google Video Engine"
    "Google News Engine"
    "YouTube engine"
  }
  package "worker2" {
     "DuckDuckGo engine"
     "DuckDuckDefinition engine"
     "Wikipedia engine"
     "Wikidata engine"
  }
  package "worker3" {
     "Bing engine"
     "Yandex engine"
     "Qwant engine"
  }

  front -down-> worker1: UDS or TCP
  front -down-> worker2: UDS or TCP
  front -down-> worker3: UDS or TCP

}

@enduml
-->

## Workers

Each worker is a Python process started when searx is started and keep running as long the instance is running. It is either:
* a [AGSI](https://asgi.readthedocs.io/en/latest/) application (use [starlette](https://www.starlette.io/))
* a simple [UDS server](https://docs.python.org/3/library/asyncio-stream.html#asyncio.start_unix_server)
* perhaps late a [WebSocket server](https://websockets.readthedocs.io/en/stable/intro.html). Purpose: put the worker on a different host and use only HTTP request between the front-end and backend.

For sure there is an overhead (note: current implementation create a new thread per engine and per user request). A worker provide an internal API allows the "Searx front end" to:
* send a SearchQuery and get the results
* get the statistics.

Each worker:
* has it own HTTPS connection pool, and keep statistics.
* is dedicated to some engines. Engines from the same company are grouped on the same worker to use the same HTTP connection pool.
* most probably settings.yml will allow to configure this.
  
This architecture:
* solves the issue [share data between uwsgi workers #1813](https://github.com/asciimoo/searx/issues/1813): there is no need to share data.
* allows to use [sympy](https://github.com/asciimoo/searx/pull/384): sympy runs inside a worker, if it crashes, the process can be killed.
* allows a worker to be implemented in any languages (or to use already [existing  code](https://weboob.org/applications/) )
* may allow to skip Morty for the image proxy (if the performance are good enough).
* makes the setup easier: no need to install / configure uwsgi.

But:
* the templates are executed on the front-end (make sense actually).
* if for some reason a worker is killed and restarted, the statistics are lost. Same problem if there are different workers spread over different locations.
* the plugins are executed on the front-end.

### Should the plugin runs on the worker ?

In the [current implementation](https://github.com/asciimoo/searx/blob/6e37255e59693d7a3768491b2b8d06441051131f/searx/search.py#L545-L553) (or [this PR](https://github.com/asciimoo/searx/blob/8880e3cc7b113000edf08ccaf8a0e1afd0e409f4/searx/search.py#L530-L541)), the plugins are executed in this order:
1. call pre_search plugins.
2. call the engines, merge the results.
3. call the on_result plugins.
4. call the post_search plugins.

[This PR](https://github.com/asciimoo/searx/pull/1726) rewrites the URL of Youtube and Twitter to use Invidious and Nitter respectively. Now if a user search for some videos, the results may contains some YouTube links and Invidious links. The results won't be merged, then the on_result plugins will rewrite the YouTube links, and may create duplicate results.

The only way to this, is to execute the on_result plugins on each workers. 

Related to the issue [#1225](https://github.com/asciimoo/searx/issues/1225)

### Engine implementation

The idea is to have a dedicated module to provide a stable API to the engine implementation:
* how to make a request.
* how to parse HTML and JSON.

The purpose is to implement this issue: [Engine code: describe which XPath can fail, which must not. #1802](https://github.com/asciimoo/searx/issues/1802). Then to get some statistics about which engine, XPath query and JSON query fail (in percentage). And if there is no privacy issue, searx.space can collect the different statistics to detect more easily which engines is (about to  fail|failing).

### HTTP client

[requests](https://requests.readthedocs.io/en/master/) doesn't provide an async API.

The other choices:
* [pycurl](https://github.com/asciimoo/searx/pull/1725) will be a mess because of the different libcurl version / implementation. And it will be a lot of work to maintain the code.
* [aiohttp](https://docs.aiohttp.org/en/stable/client.html). This is the choice of [my-spot](https://gitlab.e.foundation/e/cloud/my-spot) (a fork of searx).
* [httpx](https://github.com/encode/httpx).

I would go for httpx because the code is super clean even it [_seems_ slower on this microbenchmark](https://gist.github.com/dalf/90129096b4cccdeb6d2f504a18b81b2b).

Two third parties add socks5 proxy support:
* https://github.com/encode/httpx/issues/203
* https://github.com/romis2012/httpx-socks

There is a PR about [source IP selection](https://github.com/encode/httpcore/pull/100).

### Watchdog

Perhaps a watchdog is requires to make sure all worker are up and running (a dedicated process). Example: a process doesn't eat all the CPU resources (like sympy can do). It is not requires as a first step.

## Front end

The front-end is an [AGSI](https://asgi.readthedocs.io/en/latest/) application and run with [starlette](https://www.starlette.io/).

Purposes:
* answer user query:
  1. parse the user query
  2. dispatch them to the workers
  3. render using jinja2 template.
* provide an API to get the statistics:
  1. get the statistics from each worker
  2. merge them
  3. return the merged result
* image proxy (or if the performance are not good enough, remove it and rely on Morty). [Link to the current implementation for reference](https://github.com/asciimoo/searx/blob/6e37255e59693d7a3768491b2b8d06441051131f/searx/webapp.py#L877-L922)
* deliver the static files (even if a reverse proxy can take over this task).
* deal with the localization.

