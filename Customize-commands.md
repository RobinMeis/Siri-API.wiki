Commands are stored in the _commands.py_. Here is explained, how to add own commands to own keywords. You have to add keywords to call a function.

##Add own keywords
You have to add keywords in the __init__ function of the commands class. There is a comment were you are told to add your keywords below.
`self.keywords.append({'find': [['turn', '*', 'light', '*'], 'equal keyword'], 'call': 'my_function'})`
You see a find and a call section. In the call section you put the function you want to be called if the required keywords from the find section are found. You can define multiple keywords, separated with a , . If you put a string there, it will be looked for equal questions. If you put a list there, you can put wildcards between your required keywords. The value of the wildcard is the text between the keywords. You can add as many keywords as you want. If you used the single string (equal keyword), then the wildcards argument in the called function will be None.  
In this case, if you would ask "turn on light 1", you would get the wildcards on and 1 in a dictionary. So you could determine what to do with just a single function

####More about wildcards
If you want more than one word to match, you have to set it as a phrase instead of separated words. It would have to look like this: `self.keywords.append({'find': [['can you start the', '*', 'please'], 'call': 'my_function'})`.

##Write your own command
To write your own command, you have to add a new definition to the commands class. The definition must take the parameter self, q and wildcards. q contains the question and wildcards containing the strings that have been found on the position of stars. In the function you can write any valid Python3 code. If you want to use the predefined chat style, read below.

##Use chat style
To use the chat style you have to run the following code:

```python
html = document(self.connection)  
html.title("Error")  
html.incoming(q)  
html.outgoing("Sorry, I don't know how to do that")  
html.send()  
```

You can replace the texts with your own. All functions of html class expect strings. They can also come from variables.
Instead of sending text, you can also send a redirect:
```python
html = document (self.connection)  
html.redirect("http://target.com/test")  
html.send()
```

The HTML class also offers a HTTP request function:
  html.request("http://myurl")  
This can be useful if you want to call a HTTP API. The function returns the content of the requested webpage.