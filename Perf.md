Benching in-memory dataset iteration

```python

import json                                                                                         
import re                                                                                           
import os                                                                                           
from collections import defaultdict                                                                 
                                                                                                    
DATA_PATH = '/data/memories/'                                                                       
                                                                                                    
CATEGORIES = defaultdict(lambda: 'all', {                                                           
    'movie': 'movies',                                                                              
    'movies': 'movies',                                                                             
    'tv': 'tvs',                                                                                    
    'tvs': 'tvs',                                                                                   
})                                                                                                  
                                                                                                    
def load_category(category):                                                                        
    with open(os.path.join(DATA_PATH, category), 'r') as content:                                   
        return content.readlines()                                                                  
                                                                                                    
categories = CATEGORIES.values() + [CATEGORIES.default_factory()]                                   
data = {category: load_category(category) for category in categories}                               
                                                                                                    
                                                                                                    
def match1(pattern, category, limit=None):                                                          
    regex = re.compile(pattern, re.IGNORECASE)                                                      
    is_match = lambda line: re.search(regex, line)                                                  
    return map(json.loads,                                                                          
                filter(is_match, data[category])[:limit])                                           
                                                                                                    
                                                                                                    
def match2(pattern, category, limit=None):                                                          
    regex = re.compile(pattern, re.IGNORECASE)                                                      
    is_match = lambda line: re.search(regex, line)                                                  
    return filter(is_match, data[category])[:limit]                                                 
                                                                                                    
                                                                                                    
def match3(pattern, category, limit=None):                                                          
    regex = re.compile(pattern, re.IGNORECASE)                                                      
    is_match = lambda line: re.search(regex, line)                                                  
    return [line for line in data[category] if is_match(line)][:limit]                                
```

```
>>> import timeit

>>> timeit.timeit(lambda *args, **kwargs: match1('sous', 'movies', 10), number=10)
24.35421085357666

>>> timeit.timeit(lambda *args, **kwargs: match2('sous', 'movies', 10), number=10)
24.44762110710144

>>> timeit.timeit(lambda *args, **kwargs: match3('sous', 'movies', 10), number=10)
25.607383012771606

```
