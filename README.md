# How to Enable or Disable the Tooltip Based on Event Field

This example repository demonstrates how to conditionally enable or disable the [JavaScript Scheduler](https://www.syncfusion.com/javascript-ui-controls/js-scheduler) tooltip based on an event field using the scheduler's hover event. It showcases a practical approach for controlling tooltip visibility based on custom event properties.

## Features

- Demonstrates dynamic tooltip enable/disable functionality based on event properties
- Utilizes Syncfusion EJ2 JavaScript Scheduler component
- Integrates Syncfusion components via CDN
- Implements hover event handling to check event field values
- Shows how to update component properties dynamically based on user interactions
- Includes sample event data with Enable/Disable flags

## Installation

1. Clone or download this repository
2. Open `Sample.html` in a modern web browser
3. The scheduler will render with sample events that have tooltip control based on the Enable field

## Usage

The Scheduler component is configured with a hover event handler that dynamically controls tooltip visibility based on the event's Enable field:

```javascript
var scheduleObj = new ej.schedule.Schedule({
    width: "100%",
    height: "650px",
    selectedDate: new Date(2018, 1, 15),
    hover: function (args) {
        if (args.element.classList.contains("e-appointment")) {
            var event = this.getEventDetails(args.element);
            this.eventSettings.enableTooltip = event.Enable;
            this.dataBind();
        }
    },
    eventSettings: {
        dataSource: data,
        enableTooltip: true
    }
});
scheduleObj.appendTo('#Schedule');
```

When hovering over an event, the hover event checks the event's `Enable` field and dynamically sets the `enableTooltip` property. Events with `Enable: true` will display tooltips, while events with `Enable: false` will not.

## Documentation

- General Syncfusion docs: https://help.syncfusion.com/
- JavaScript introduction: https://ej2.syncfusion.com/javascript/documentation/introduction/
- Schedule component (JavaScript): https://ej2.syncfusion.com/javascript/documentation/schedule/getting-started
