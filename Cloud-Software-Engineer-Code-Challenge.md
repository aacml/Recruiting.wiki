We have created a small technical test for you to showcase how you work.

Your task will be to create a dockerized microservice that queries, filters and transforms a given api. 

## Challenge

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
            {
              "links": [
                {
                  "label": "Sortiment - Alter - Baby & Kleinkind - 0-6 Monate",
                  "url": "http:\/\/www.mytoys.de\/0-6-months\/"
                },
                {
                  "label": "Sortiment - Alter - Baby & Kleinkind - 7-12 Monate",
                  "url": "http:\/\/www.mytoys.de\/7-12-months\/"
                }
              ]
            }
            ```
        * That can be invoked via
            ```bash
            curl http://localhost/links
            ```
            Feel free to use any port or basepath, but [document](#documentation) it's configuration or usage.
        * Accepts the optional **GET-Parameter** `parent`.
            
            Examples:
            * Request:
                ```bash
                curl http://localhost/links?parent=Alter
                ```
            * Response:
                ```json
                {
                  "links": [
                    {
                      "label": "Baby & Kleinkind - 0-6 Monate",
                      "url": "http:\/\/www.mytoys.de\/0-6-months\/"
                    },
                    {
                      "label": "Baby & Kleinkind - 7-12 Monate",
                      "url": "http:\/\/www.mytoys.de\/7-12-months\/"
                    }
                  ]
                }
                ```
            * Request:
                ```bash
                curl http://localhost/links?parent=Baby%20%26%20Kleinkind
                ```
            * Response:
                ```json
                {
                  "links": [
                    {
                      "label": "0-6 Monate",
                      "url": "http:\/\/www.mytoys.de\/0-6-months\/"
                    },
                    {
                      "label": "7-12 Monate",
                      "url": "http:\/\/www.mytoys.de\/7-12-months\/"
                    }
                  ]
                }
                ```
            * Request:
                ```bash
                curl http://localhost/links?parent=0-6%20Monate
                ```
            * Response:
                ```json
                {
                  "links": [
                    {
                      "label": "0-6 Monate",
                      "url": "http:\/\/www.mytoys.de\/0-6-months\/"
                    }
                  ]
                }
                ```
                
### Technical requirements
* Implement the microservices functionality using java or kotlin.
* Provide a Dockerfile which encapsulates this microservice.
* Assume that our testing environment meets the following dependencies:
    * It is a UNIX system. In our case it will be a linux virtual machine.
    * It provides [docker](https://www.docker.com/).
    * It provides bash.
    * Hint: There is **no java runtime or sdk installed**. Make sure to build and run your project inside docker containers.
    * Hint: There is git installed so if you provide your solution on github we can simply clone it to the test environment.
    Also we want to encourage you to share your solution to us via GitHub.
    * Hint: Feel free to implement bash-scripts for building, running and test the microservice.
* Think about HTTP-response-headers and -codes (e.g. there is no item whose label matches `parent`).
* Consider test coverage: unit test and/or integration test
    
### Documentation
* Provide a documentation how to build and make it run on a host such as our test environment.
    * As mentioned above in [Technical Requirements](#technical-requirements) we encourage you to
    use GitHub. So feel free to document using (Markdown)[https://github.github.com/gfm/] for this.
* Feel free to specify your microservice's endpoint and datastructure(s) using [OpenApi/Swagger](https://www.openapis.org/).
    * This is not necessarily required, but if you are experienced with this technique, don't hide it.

### Additional Hints
* Feel free to use any frameworks for networking and JSON processing.
* We like git. So feel free to send us the link to your git repository on
  github, bitbucket, etc or send us the project as zipped archive.
* If you have any questions, email us and we can add it to this task.

**Good Luck!**