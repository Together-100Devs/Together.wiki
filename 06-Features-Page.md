# Features Page

### JSON Test Server Summary

We've created a JSON Test server for stress-testing the events calendar. We use [JSON Generator](https://app.json-generator.com/) to generate the event data and that data can be stored in the `root/client/src/test` folder under the file name `events.json`

### Generating new JSON Test Data

You will need to go access [JSON Generator](https://app.json-generator.com/) to generate new data. Our current template for creating JSON data is:

```
JG.repeat(20, 30, {
  date: JG.date(new Date(2022, 10, 1), new Date(2022, 11, 31)),
  user: function (){
   return this.title.slice(0, -8)+`#${Math.floor(Math.random()*1000)}`
  },
  title: JG.firstName()+"'s event",
  endTime: function (){
  	let currentTime = this.date.getTime()
    let randomNum = Math.floor(Math.random()*60*60*1000)
    return new Date(currentTime + randomNum).toLocaleString('en-US',{hour: '2-digit', minute:'2-digit'})
  },
  location: JG.random('remo', 'discord'),
  createdAt: function (){
    return new Date()
  },
  startTime: function (){
    return `${this.date.toLocaleString('en-US',{hour: '2-digit', minute:'2-digit'})}`;
  },
  description: JG.loremIpsum({units: 'words', count: 10,}),
  recurringDates: {
    days: function newDays(){
    let daysCount = Math.floor(Math.random()*7)
    let daysArr = []
    let daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
    for(let i = 0; i <= daysCount; i++){
      let randomNum = Math.floor(Math.random()*7)
        if(daysArr.indexOf(daysOfWeek[randomNum]) === -1){
          daysArr.push(daysOfWeek[randomNum]) 
      }
    }
  return  daysArr
	},
    rate: JG.random('Weekly', 'No Recurring'),
  },
});
```
Once you click `update` the generator will output JSON data on the right side of the screen. From there you can update the `events.json` file.

**Important:** The above template needs to match the schema of the application. In the event that the schema is updated the above template will need to be edited. Be wary of the template being outdated when working with branches addressing schema updates. 

### JSON Test Server Setup

To start the server execute
- `npm run dev-concurrent-mockServer`

| Doc | Overview |
|--|--|
| [JSON Test Server Summary](./01-JSON-test-server-summary-team.md) | A brief summary |
| [Generating new JSON Test Data](./02-generating-new-JSON-test-data.md) | How to generate new Json Test Data |
| [JSON Test Server Setup](./03-JSON-test-server-setup.md) | How to start a new JSON Test Server |



