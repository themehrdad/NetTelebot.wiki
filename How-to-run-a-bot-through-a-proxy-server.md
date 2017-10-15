Use proxy connection is very easy. Just call this method when initializing the application

```c#
        private static void EnableProxy()
        {
            WebProxy proxyObject = new WebProxy("http://192.168.1.254:3128/", true);
            WebRequest.DefaultWebProxy = proxyObject;
        }
```

"http://192.168.1.254:3128/" - replace the address of your proxy server.