We have created a small technical test for you to showcase how you work.

Your task will be to create a dockerized microservice that queries, filters and transforms a given API.

## Challenge

* Implement the following [use case](#use-case) regarding the [requirements](#requirements)

### Use Case
* The API Endpoint to be processed by your microservice is
  `https://mytoysiostestcase1.herokuapp.com/api/navigation` and
  requires the API-Key
  `hz7JPdKK069Ui1TRxxd1k8BQcocSVDkj219DVzzD` as `x-api-key` request
  header field.
    - You can preview the response in the terminal if you use curl with the
      header option to set the x-api-key
        ```bash
        curl -H 'x-api-key:hz7JPdKK069Ui1TRxxd1k8BQcocSVDkj219DVzzD'  https://mytoysiostestcase1.herokuapp.com/api/navigation
        ```
	- The JSON structure of the response:
        ```json
        {
          "navigationEntries": [{
            "type": "section",
            "label": "Sortiment",
            "children": [{
              "type": "node",
              "label": "Alter",
              "children": [{
                "type": "node",
                "label": "Baby & Kleinkind",
                "children": [{
                    "type": "link",
                    "label": "0-6 Monate",
                    "url": "http:\/\/www.mytoys.de\/0-6-months\/"
                }, {
                    "type": "link",
                    "label": "7-12 Monate",
                    "url": "http:\/\/www.mytoys.de\/7-12-months\/"
                }, {
                    "type": "link",
                    "label": "13-24 Monate",
                    "url": "http:\/\/www.mytoys.de\/13-24-months\/"
                }]
              }, {
                "type": "node",
                "label": "Kindergarten",
                "children": [{
                  "type": "link",
                  "label": "2-3 Jahre",
                  "url": "http:\/\/www.mytoys.de\/24-47-months\/"
                }, {
                  "type": "link",
                  "label": "4-5 Jahre",
                  "url": "http:\/\/www.mytoys.de\/48-71-months\/"
                }]
              }]
            }]
          }]
        }
        ```

* Your microservice has to provide the following **http endpoint**:
    * **/links**
        * That provides a JSON of the following structure:
            ```json
            [
              {
                "label": "Sortiment - Alter - Baby & Kleinkind - 0-6 Monate",
                "url": "http:\/\/www.mytoys.de\/0-6-months\/"
              },
              {
                "label": "Sortiment - Alter - Baby & Kleinkind - 7-12 Monate",
                "url": "http:\/\/www.mytoys.de\/7-12-months\/"
              },
              {
                "label": "Sortiment - Alter - Baby & Kleinkind - 13-24 Monate",
                "url": "http:\/\/www.mytoys.de\/13-24-months\/"
              },
              {
                "label": "Sortiment - Alter - Kindergarten - 2-3 Jahre",
                "url": "http:\/\/www.mytoys.de\/24-47-months\/"
              },
              {
                "label": "Sortiment - Alter - Kindergarten - 4-5 Jahre",
                "url": "http:\/\/www.mytoys.de\/48-71-months\/"
              }
            ]
            ```
        * That can be invoked via
            ```bash
            curl http://localhost/links
            ```
            You can use any port or basepath, but document it's configuration or usage.
        * Accepts the optional **GET-Parameter** `parent`.

            Examples:
            * Request:
                ```bash
                curl http://localhost/links?parent=Alter
                ```
            * Response:
                ```json
                [
                  {
                    "label": "Baby & Kleinkind - 0-6 Monate",
                    "url": "http:\/\/www.mytoys.de\/0-6-months\/"
                  },
                  {
                    "label": "Baby & Kleinkind - 7-12 Monate",
                    "url": "http:\/\/www.mytoys.de\/7-12-months\/"
                  },
                  {
                    "label": "Baby & Kleinkind - 13-24 Monate",
                    "url": "http:\/\/www.mytoys.de\/13-24-months\/"
                  },
                  {
                    "label": "Kindergarten - 2-3 Jahre",
                    "url": "http:\/\/www.mytoys.de\/24-47-months\/"
                  },
                  {
                    "label": "Kindergarten - 4-5 Jahre",
                    "url": "http:\/\/www.mytoys.de\/48-71-months\/"
                  }
                ]
                ```
            * Request:
                ```bash
                curl http://localhost/links?parent=Baby%20%26%20Kleinkind
                ```
            * Response:
                ```json
                [
                  {
                    "label": "0-6 Monate",
                    "url": "http:\/\/www.mytoys.de\/0-6-months\/"
                  },
                  {
                    "label": "7-12 Monate",
                    "url": "http:\/\/www.mytoys.de\/7-12-months\/"
                  },
                  {
                    "label": "13-24 Monate",
                    "url": "http:\/\/www.mytoys.de\/13-24-months\/"
                  }
                ]
                ```
        * Accepts the optional **GET-Parameter** `sort`.
            * Implement it as specified [here](https://specs.openstack.org/openstack/api-wg/guidelines/pagination_filter_sort.html#sorting).
            * In our case the keys are `label` and `url`.
            * Examples:
                * `curl http://localhost/links?sort=url`
                * `curl http://localhost/links?sort=label:asc,url`
                * `curl http://localhost/links?sort=url:desc`

### Requirements
* Implement the microservices functionality using Java or Kotlin.
* Provide a Dockerfile which encapsulates this microservice.
* Assume that our testing environment meets the following dependencies:
    * It is a UNIX system. In our case it will be a linux virtual machine.
    * It provides [docker](https://www.docker.com/).
    * It provides bash.
    * There is **no Java runtime or SDK installed**. Make sure to build and run your project inside docker containers.
* Think about HTTP-response-headers and -codes (e.g. there is no item whose label matches `parent`).
* Consider test coverage: unit test and/or integration test
* Write a paragraph or two on how you approached the work and what you considered during development.
* Provide a README.md in which you describe how to make it run.
* If you have time to kill specify your microservice's endpoint and datastructure(s) using [OpenApi/Swagger](https://www.openapis.org/).
    * This is not necessarily required, but if you are experienced with this technique, don't hide it.
* We like git. So feel free to send us the link to your git repository on
  github, bitbucket, etc or send us the project as zipped archive.

### Hints
* Feel free to use open-source-frameworks and -libraries.

## Additional Information
If you have any questions, email us and we can add it to this task.

**Good Luck!**
