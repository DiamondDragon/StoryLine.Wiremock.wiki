**StoryLine.Wiremock** provides one action used to define HTTP request mocks. This actions consists of two major methods:
* `Request()` defines patterns used to find proper response which is going to be sent to caller.
* `Response()` defines response properties which sent to caller (status, body, headers).
So typical stub definition looks as follows:
```c#
            Scenario.New()
                .When()
                    .Performs<MockHttpRequest>(x => x
                        .Request(req => req
                            .Path()
                                .EqualsTo("/xxx")
                                .Method("GET"))
                        .Response(res => res
                            .Status(200)
                            .Body("Text")))
                .Run();
```

## Request()
