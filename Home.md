`const mockSleep = [
  {
    date: "2019-06-10",
    asleep: {
    startTime: "2019-06-09T19:00:00Z",
     endTime: "2019-06-10T023:07:07Z",
     hours: 8
     },
    inBed: {
      startTime: "2019-06-08T20:00:00Z",
      endTime: "2019-06-09T03:07:07Z",
      hours: 7
    }
  }]
  
const sleep1 = obj => {
  return obj.map(({ date, inBed }) => {
    const { startTime, endTime } = inBed;

    const xAxisPosition = new Date(date).getTime();
    const start = new Date(startTime).getTime();
    const end = new Date(endTime).getTime();

    return [start, end];
  });
};

Highcharts.chart('container', {

  chart: {
    type: 'columnrange',
    inverted: true
  },
  
  title: {
    text: "Sleep vs Activity"
  },

  yAxis: {
    opposite: false,
    type: "datetime",
    tickmarkPlacement: "on",
    tickInterval: 3600 * 1000,
    dateTimeLabelFormats: {
      second: "%H:%M:%S",
      minute: "%H:%M:%S",
      hour: "%H:%M:%S",
      day: "%H:%M:%S",
      week: "%H:%M:%S",
      month: "%H:%M:%S",
      year: "%H:%M:%S"
    },
    labels: {
      formatter: function() {
        return Highcharts.dateFormat("%H:%M %p", this.value);
      }
    }
  },


     xAxis: {
    categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
      'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
  },
   

  legend: {
    enabled: false
  },

  plotOptions: {
    series: {
      pointWidth: 30
    }
  },

 tooltip: {
    valueSuffix: '°C'
  },

  series: [
    {
      type: "columnrange",
      color: "red",
      data: sleep1(mockSleep)
    }
  ]
});
`