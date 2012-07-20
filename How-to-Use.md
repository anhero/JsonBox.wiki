This page contains some examples on how to use the Json Box C++ library.

## Create some JSON programmatically
Let's write some code to generate the following JSON:

    {
        "menu": {
            "id": "file",
            "value": "File",
            "popup": {
                "menuitem": [
                    { "value": "New", "onclick": "CreateNewDoc()" },
                    { "value": "Open", "onclick": "OpenDoc()" },
                    { "value": "Close", "onclick": "CloseDoc()" }
                ]
            }
        }
    }

We'd have to write this code: