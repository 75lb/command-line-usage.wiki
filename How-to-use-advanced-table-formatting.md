Both `optionList` and `content` section types can be configured to use [table-layout](https://github.com/75lb/table-layout#table-). Also see the table-layout [API](https://github.com/75lb/table-layout/blob/master/docs/API.md) and [examples folder](https://github.com/75lb/table-layout/tree/master/example).

# Table layout in a `optionList`

This example overrides the default column widths and adds flame padding.

## Code

```js
const getUsage = require('command-line-usage')
const optionDefinitions = [
  {
    name: 'help',
    description: 'Display this usage guide.',
    alias: 'h',
    type: Boolean
  },
  {
    name: 'src',
    description: 'The input files to process. This is some additional text existing solely to demonstrate word-wrapping, nothing more, nothing less. And nothing in between.',
    type: String,
    multiple: true,
    defaultOption: true,
    typeLabel: '{underline file} ...'
  },
  {
    name: 'timeout',
    description: 'Timeout value in ms.',
    alias: 't',
    type: Number,
    typeLabel: '{underline ms}'
  }
]

const sections = [
  {
    header: 'A typical app',
    content: 'Generates something {italic very} important.'
  },
  {
    header: 'Options',
    optionList: optionDefinitions,
    tableOptions: {
      columns: [
        {
          name: 'option',
          noWrap: true,
          padding: { left: '🔥  ', right: '' },
          width: 30
        },
        {
          name: 'description',
          width: 50,
          padding: { left: '', right: '   🔥' }
        }
      ]
    }
  }
]

console.log(getUsage(sections))
```

## Output

<img width="700" src="https://raw.githubusercontent.com/75lb/command-line-usage/master/example/screens/option-list-options.png">


# Table layout in a section

Another demo showing a couple of sections, the first with one column, the second with two.

## Code

```js
import commandLineUsage from 'command-line-usage'
import optionDefinitions from './assets/example-options.js'

const sections = [
  {
    header: 'Background information',
    content: {
      options: {
        columns: [
          { name: 'column 1', maxWidth: 60 }
        ]
      },
      data: [
        {
          'column 1': "Before you use this tool there is something you should know. You might not consider this information relevant and you would be correct. However, it demonstrates table layout and that's why we're here."
        }
      ]
    }
  },
  {
    content: {
      options: {
        columns: [
          { name: 'column 1', maxWidth: 30 },
          { name: 'column 2', maxWidth: 40 }
        ]
      },
      data: [
        {
          'column 1': '{yellow.underline The Kingdom of Scotland} was a state in north-west Europe traditionally said to have been founded in 843, which joined with the Kingdom of England to form a unified Kingdom of Great Britain in 1707. Its territories expanded and shrank, but it came to occupy the northern third of the island of Great Britain, sharing a land border to the south with the Kingdom of England. It suffered many invasions by the English, but under Robert I it fought a successful war of independence and remained a distinct state in the late Middle Ages. In 1603, James VI of Scotland became King of England, joining Scotland with England in a personal union. In 1707, the two kingdoms were united to form the Kingdom of Great Britain under the terms of the Acts of Union. ',
          'column 2': "{yellow.underline Operation Barbarossa} (German: Unternehmen Barbarossa) was the code name for Nazi Germany's invasion of the Soviet Union during World War II, which began on 22 June 1941. Over the course of the operation, about four million soldiers of the Axis powers invaded Soviet Russia along a 2,900 kilometer front, the largest invasion force in the history of warfare. In addition to troops, the Germans employed some 600,000 motor vehicles and between 600–700,000 horses. The operation was driven by Adolf Hitler's ideological desire to conquer the Soviet territories as outlined in his 1925 manifesto Mein Kampf ('My Struggle'). It marked the beginning of the rapid escalation of the war, both geographically and in the formation of the Allied coalition."
        }
      ]
    }
  }
]

console.log(commandLineUsage(sections))
```

## Output

<img width="700" src="https://user-images.githubusercontent.com/1247980/222959131-6e279f00-0e93-417d-945d-876e2133dcce.png">
