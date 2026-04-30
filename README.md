# SBT-Introduction-to-OSINT-Course-Capstone

## Challenge Scenario
You work for a law enforcement organisation, and you have been assigned to track a person-of-interest, that is believed to be associated with a hacking group that recently compromised a Managed Service Provider (MSP) and are trying to sell the stolen credentials on both the clear net and dark web. Another team is focusing on the dark web lead, so you have been tasked with using OSINT sources to build up a profile on the individual and attempt to locate any evidence that links them to the MSP breach and sale of account details. You have been provided with some information to start your investigation. You should use any of the sources or tools taught in this course, that you deem to be applicable and appropriate. We know that the email address used to register the Twitter account is fake, so do not include this in your report.

## Challenge Resources
Your manager has provided you with the following starting information:

Twitter handle used by actor: @sp1ritfyre
You can download a list of the information you have been asked to retrieve about the subject (.txt file). You should use this to help you find the right information, ready to hand in during the Challenge Submission in the next lesson. This will help to keep you on track, and not gather information that is not relevant to the current investigation. See the “Tips and Advice” section below before starting.

## The Challenge Report
<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/9768131f-e22f-4917-915b-d5b443928a7f" />

## Methodology
The investigation followed a structured OSINT approach\
*  Username reconnaissance with help of search engines
*  Social media profiling (twitter, blogger)
*  Encoded data analysis (Base64, hexa decimal decoding)
*  Link analysis
*  Cross-paltform identity correlation

## Skills Demonstrated
*  OSINT
*  Digital footprint analysis
*  Data decoding
*  Identity Correlation
*  Threat profiling

## SOLUTION
### Step 1
I googled the given twitter handle of the hacker (@sp1ritfyre)\
<img width="450" height="150" alt="image" src="https://github.com/user-attachments/assets/f99b3733-b5f3-4df9-a7ef-5817ed6a8f05" />\
The above is the twitter account we can find

### Step 2
After clicking the twitter account, we get directed to the hacker's twitter account.\
<img width="542" height="696" alt="image" src="https://github.com/user-attachments/assets/85deb668-b95f-4e65-9f24-fa61d0de6140" />\
Here we can find a hyperlink (blue color), when clicked the link it redirects to warning page (this link may be unsafe). Further observation of the random letters and numbers, it states that it is actually a base64 encoded string
When decoded the string, it gives the result as:\
<img width="528" height="465" alt="image" src="https://github.com/user-attachments/assets/0481349a-1f0f-4c56-a6b5-8dac8e3df72d" />

### Step 3
<img width="288" height="244" alt="image" src="https://github.com/user-attachments/assets/ed2a831e-5f8d-427d-872e-b6041be9f257" />\
The other link Blogger.com is clicked, when opened it shows as below:/\
<img width="498" height="254" alt="image" src="https://github.com/user-attachments/assets/eb5feb52-d335-47da-83b3-0a471b9bc92e" />\
When "email" is clicked we can find the mail id as "d1ved33p@gmail.com" and from the location "68747470733a2f2f73616d6d6965776f6f647365632e626c6f6773706f742e636f6d" we get the decoded string as "https://sammiewoodsec.blogspot.com"\
<img width="726" height="214" alt="image" src="https://github.com/user-attachments/assets/3a16cfb5-69d9-49f6-a545-36b8770aa657" />\

### Step 4
Visiting the website https://sammiewoodsec.blogspot.com gives us a a blogger site.\
<img width="600" height="427" alt="image" src="https://github.com/user-attachments/assets/0165c6ce-08c4-47f2-80f7-e97d446f3408" />\
<img width="400" height="290" alt="image" src="https://github.com/user-attachments/assets/2362528f-4a23-4591-adf8-65a9220f62fd" />\
After clicking "View my complete profile" below the hacker's picture, we get the below information\
<img width="788" height="653" alt="image" src="https://github.com/user-attachments/assets/fab20622-3eda-43b5-b9f8-2de5782cf63f" />

## RESULTS
1. What is the hacker’s first name?
Sam
2. What is the hacker’s last name?
Woods
3. What is the hacker’s age?
23
4. What country does the hacker live in?
United Kingdom
5. What are some of the hacker’s interests?
(choose 5)
Security, Photography, Gaming, Malware, Analysis and Camping
6. What company does the hacker work for?
Philman Security Inc
7. What is the hacker’s position within the company?
Junior Penetration Tester
8. What is the full url of the website owned by the hacker?
https://redhunt.net
9. List any full URLs of websites not owned, but used by the hacker (Blogs only)
https://spiritfyrehackerstories.blogspot.com/
https://sammiewoodsec.blogspot.com/
10. What email address has been used by the hacker?
dived33p@gmail.com
