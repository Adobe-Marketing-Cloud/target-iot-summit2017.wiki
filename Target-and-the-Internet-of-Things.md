# Target and the Internet of Things

##Introduction

Personalization is everywhere, and with Adobe Target APIs, you can enable a consistent and continuous experience across a wide variety of digital touch-points. In this wiki we will show how Adobe Target can be used to deliver personalization and targeting to any Internet-connected device, such as a Smart Lightbulb, Amazon Echo, TV screen or in-store digital signage. We will cover how you can create a Alexa SkillSet that can interact with the Target Apis.

## Alexa - from Amazon: Getting the Target Skill going

Alexa, the voice service that powers Amazon Echo, provides capabilities, or skills, that enable customers to interact with devices in a more intuitive way using voice. Examples of Alexa skills include the ability to play music, answer general questions, set an alarm or timer, and more. As a first step visit the [Alexa Skill Set](https://developer.amazon.com/alexa-skills-kit) site and get your developer account going. Next, we will set you up with the instructions to create the Skill for this Tech Session.

## Step by Step guide for Alexa Skill set.

* Step 1: Login to the Amazon dev console
![](http://adobe-marketing-cloud.github.io/target-iot-summit2017/public/images/amazon_dev_console.png)

* Step 2: Create a new Skill Set
![](http://adobe-marketing-cloud.github.io/target-iot-summit2017/public/images/add_new_skill.png)

* Step 3: Enter the skill info
![](http://adobe-marketing-cloud.github.io/target-iot-summit2017/public/images/enter_skill_info.png)

* Step 4: Register the intent schema
![](http://adobe-marketing-cloud.github.io/target-iot-summit2017/public/images/intent_schema.png)

Here is what our sample schema looks like:
`{`
  `"intents": [`
    `{`
      `"intent": "UpdateOfferContent",`
      `"slots": [`
        `{`
          `"name": "content",`
          `"type": "AMAZON.LITERAL"`
        `}`
      `]`
    `},`
    `{`
      `"intent": "UpdateOffer",`
      `"slots": [`
        `{`
          `"name": "name",`
          `"type": "AMAZON.LITERAL"`
        `},`
        `{`
          `"name": "content",`
          `"type": "AMAZON.LITERAL"`
        `}`
      `]`
    `},`
    `{`
      `"intent": "GetContent"`
    `},`
    `{`
      `"intent": "SayHello"`
    `},`
    `{`
      `"intent": "Reset"`
    `},`
    `{`
      `"intent": "IotSlide"`
    `}`
  `]`
`}`

* Step 5: Set up the Utterances to map the intent to a phrase to trigger it
![](http://adobe-marketing-cloud.github.io/target-iot-summit2017/public/images/utterances.png)

## 

`GetContent give me the content`
`GetContent what's the content`
`GetContent tell me the conent`
`GetContent get the conent`
`GetContent get M box content`
`GetContent serve M box request`
`GetContent serve M box`
`SayHello say hi`
`SayHello say hello`
`SayHello say welcome`
`Reset reset`
`Reset flush`
`IotSlide show the I O T slide`
`IotSlide show an I O T slide`
`IotSlide show the slide`

* Step 6: Create a endpoint like Amazon Lambda that is going to service the actual request
![](http://adobe-marketing-cloud.github.io/target-iot-summit2017/public/images/service_endpoint.png)


