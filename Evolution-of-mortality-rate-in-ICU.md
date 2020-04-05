# Data source
This data is calculated from the [[Patients recovered vs. deceased]] and the cumulative number of patients that are and have been in the ICU as reported by [Stichting NICE](https://www.stichting-nice.nl/covid-19-op-de-ic.jsp). The chart is updated once an hour.

# What am I looking at?
You are looking at a rounded percentage of patients (y-axis) in the ICU that have died up to a certain date (x-axis). This value should stabilize / flatten out as time progresses.

The formula is as follows, where d is number of deceased patients and p is cumulative number of patients that are and have been in the ICU.

![f1]


[f1]:http://chart.apis.google.com/chart?cht=tx&chl=f%28x%29%3Dd%2Fp