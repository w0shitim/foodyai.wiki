It is not easy to get nutrition of a category. The first try that I did was the following function:


`diff = []`
`simi = []`
`for names in categories['name'].unique():`
    `names = names.split(',') #'-' if name_readable column`
    `for name in names:`
        `if len(nutrition[nutrition['name'].str.contains(name)])==0:`
          `if name not in diff:`
            `diff.append(name)`
        `else:`
          `if name not in simi:`
            `simi.append(name)`

`len(diff),len(simi)`