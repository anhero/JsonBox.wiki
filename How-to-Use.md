This page contains some examples on how to use the Json Box C++ library.

## Create some JSON programmatically
Let's write some code to generate the following JSON:

    {
        "menu": {
            "id": "file",
            "value": "File",
            "popup": {
                "menuitem": [
                    {
                        "value": "New",
                        "onclick": "CreateNewDoc()"
                    },
                    {
                        "value": "Open",
                        "onclick": "OpenDoc()"
                    },
                    {
                        "value": "Close",
                        "onclick": "CloseDoc()"
                    }
                ]
            }
        }
    }

We could write this code:

    JsonBox::Value root;
    
    root["menu"]["id"] = JsonBox::Value("file");
    root["menu"]["value"] = JsonBox::Value("File");
    root["menu"]["popup"]["menuitem"][2]["value"] = JsonBox::Value("Close");
    root["menu"]["popup"]["menuitem"][2]["onclick"] = JsonBox::Value("CloseDoc()");
    root["menu"]["popup"]["menuitem"][1]["value"] = JsonBox::Value("Open");
    root["menu"]["popup"]["menuitem"][1]["onclick"] = JsonBox::Value("OpenDoc()");
    root["menu"]["popup"]["menuitem"][size_t(0)]["value"] = JsonBox::Value("New");
    root["menu"]["popup"]["menuitem"][size_t(0)]["onclick"] = JsonBox::Value("CreateNewDoc()");
	
    std::cout << root;

If you look at the output, you'll notice the "value" member is not at the same place. This is because Objects are actually a `std::map<std::string, JsonBox::Value>`, so the order of the values depends on the sorting of the map (pretty much in alphabetical order for strings).

By the way, the reason why it's size_t(0) instead of simply 0 is because of an ambiguity with the other [] operator overloads for the `std::string` and the `const char *`.