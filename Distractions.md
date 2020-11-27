
We can define distractions as anything that does not support safe driving and in fact even makes it worse.

**Question: Should we monitor for specific distractions or just for hands on the wheel?**

There are so many thing people can do to get distracted will we ever be able to identify them all?

So maybe we can also just detect if the driver has his hands on the wheel.

# Pose detection
<img align="right" src="https://miro.medium.com/max/625/1*BKZqEPtvM-6xwarhABZQnA.gif 500w"/>


# StateFarm Distracted Driver dataset 

Four years ago StateFarm insurance setup a $65000 dollar competition on [Kaggle](https://www.kaggle.com/c/state-farm-distracted-driver-detection) for detecting distracted driving.

`We've all been there: a light turns green and the car in front of you doesn't budge. Or, a previously unremarkable vehicle suddenly slows and starts swerving from side-to-side. When you pass the offending driver, what do you expect to see? You certainly aren't surprised when you spot a driver who is texting, seemingly enraptured by social media, or in a lively hand-held conversation on their phone. According to the CDC motor vehicle safety division, one in five car accidents is caused by a distracted driver. Sadly, this translates to 425,000 people injured and 3,000 people killed by distracted driving every year. State Farm hopes to improve these alarming statistics, and better insure their customers, by testing whether dashboard cameras can automatically detect drivers engaging in distracted behaviors. Given a dataset of 2D dashboard camera images, State Farm is challenging Kagglers to classify each driver's behavior. Are they driving attentively, wearing their seatbelt, or taking a selfie with their friends in the backseat?`

The 10 classes to predict are:

* c0: safe driving
* c1: texting - right
* c2: talking on the phone - right
* c3: texting - left
* c4: talking on the phone - left
* c5: operating the radio
* c6: drinking
* c7: reaching behind
* c8: hair and makeup
* c9: talking to passenge