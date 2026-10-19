# Design Process Overview
## **Links**

* Poster: [https\://www\.figma.com/design/TOC7FblF76KkeeZDGilEFy/DECO3500?node-id=165-26\&t=34he9NMk0y4m5SNw-1](https://www.figma.com/design/TOC7FblF76KkeeZDGilEFy/DECO3500?node-id=165-26&t=34he9NMk0y4m5SNw-1)  
* Prototype:   
  * [https\://ellie-feng.github.io/pushnpray\_DECO3500/Prototype/index.html?station=printer](https://ellie-feng.github.io/pushnpray_DECO3500/Prototype/index.html?station=printer)  
  * [https\://ellie-feng.github.io/pushnpray\_DECO3500/Prototype/index.html?station=microwave](https://ellie-feng.github.io/pushnpray_DECO3500/Prototype/index.html?station=microwave)

## **Summary**

Our domain is serendipitous connections on campus. We designed two drawing tablets at campus waiting spots, a printer and a microwave, that give strangers a low-stakes way to connect by chance, in two modes: 

* The message board (co-located, asynchronous) shows a location-based prompt, such as “What’s for lunch today?”, where students draw responses and see what others have left.   
* Live drawing (distributed, synchronous) starts if both tablets are in use at the same moment, and the two students take turns drawing a scenario on a shared canvas until a timer runs out.

<img width="512" height="309.5" alt="image1" src="https://github.com/user-attachments/assets/f9d38153-ee42-42a4-9027-df03923c1848" />

<img width="512" height="309.5" alt="image2" src="https://github.com/user-attachments/assets/9a7c3302-b59d-4dd0-bdc7-d192c5f9d45a" />

<img width="512" height="309.5" alt="image3" src="https://github.com/user-attachments/assets/d37aed5c-ccc9-4fa5-a79b-4ca52c6f7842" />

<img width="512" height="309.5" alt="image4" src="https://github.com/user-attachments/assets/611a7518-5a1b-4cc5-a943-0a6263e7965d" />

<br></br>
**Domain Research**  
We started with low-stakes networking through shared interests. However, inspired by the Portal project, which links strangers in different cities through live video, we shifted towards unplanned, chance encounters. Research into prior attempts shaped this direction, where Sketching with Strangers showed strangers connecting through drawing alone and Next2You used a progressive reveal to build familiarity in low-stakes stages. Our Week 5 time-space matrix drew on these ideas, and the message trail and real-time connection shaped our final design.

<img width="480" height="300" alt="image5" src="https://github.com/user-attachments/assets/fbd26d8f-2712-4c90-9d7a-e06780f55890" />

<img width="353" height="170" alt="image6" src="https://github.com/user-attachments/assets/12bd810f-6f69-4479-a821-c83f7a0f209b" />

**Preliminary Interviews**  
We interviewed six students about their experiences with strangers, avoiding design ideas so we could understand the problem first. Participants wanted connection but lacked a reason to start it: “There just aren’t enough excuses to actually talk to people.” Overall, it seemed that students were open to connecting with strangers but lacked a meaningful platform or way to do so.

**Probes**  
To see whether students would contribute to a message board, we left a broad “Leave a message for the next person\!” sheet at the Dorothy Hill library printer from Friday to Monday, with three starter messages so it wouldn’t look empty. Students replied to these and to each other, including wishing a student “Happy Birthday”.  
<img width="341" height="606.25" alt="image7" src="https://github.com/user-attachments/assets/7d7befe1-9f5e-4934-be84-5dadcf19b3aa" />
<img width="341" height="606.25" alt="image8" src="https://github.com/user-attachments/assets/9b3fee79-5756-42e8-8bbc-c64098868394" />

We then tested “Leave a secret\!” by the library microwave and “Add to the drawing\!” at Central library’s printer, each for two weeks. Secrets ranged from jokes to personal admissions, so anonymity let people share more than we expected, while the drawing sheet filled with playful images. Field observations at the microwave validated the natural waiting spot, as people noticed the sheet while waiting and rarely sought it out. It drew many responses within two days and no visible negative reactions. From these probes, it was clear students were interested in participating in a co-located message board activity, and actively engaged with one another asynchronously.  

<img width="341" height="606.25" alt="image9" src="https://github.com/user-attachments/assets/f9269795-36f4-4066-b7ea-8f28b4e879a4" />
<img width="341" height="606.25" alt="image10" src="https://github.com/user-attachments/assets/ef9cdf96-f7ff-4644-930a-25881626e42f" />
<img width="341" height="606.25" alt="image11" src="https://github.com/user-attachments/assets/74a63bf7-89d1-4e84-a125-bf4cefe75e97" />
<img width="341" height="606.25" alt="image12" src="https://github.com/user-attachments/assets/9757c896-541b-4c82-8766-2589c21f5904" />

**Secondary Interviews**  
We interviewed nine students to test the concept and coded the findings using the COMB-B model. Participants said campus habits work against casual contact, where “Everyone’s always going somewhere…on their phone, or with headphones in”, and even curious participants would only engage with something they came across, not go out of their way for. We found that shared activities consistently reduced awkwardness through a participant mentioning it is “way less awkward than if we’d just been standing around trying to make small talk”. Because shared activities felt less awkward than conversation, we turned the proposal’s voice connection into drawing together, and kept the message trail as our message board.  
<img width="504" height="283.5" alt="image13" src="https://github.com/user-attachments/assets/d246827a-fd33-438c-b562-4c4646500cd0" />

**Prototype & Testing Sessions**

The minimum viable product (MVP) was built around three core features. 

1. When only a single tablet is active, users must be able to view and respond to a location-based prompt.   
2. When both tablets are active at the same time, users enter a shared collaborative drawing game.   
3. Once the game ends, users must be able to save their finished artwork. 

Using the 3C model, the message board supports communication, as strangers exchange drawings and messages over time. The turn-taking timer supports coordination, structuring who draws when. The shared canvas supports cooperation, as both people build one drawing together. Seeing the other person’s strokes appear live also gives each user awareness that someone real is on the other side.

We ran 9 testing sessions in 3 stages using different prototype versions. Two participants drew together in Apple’s Freeform app, knowing they were drawing with a stranger, before we built anything. Five sessions used a Wizard of Oz setup with our functioning prototype: a participant was told they were testing a message board while a teammate secretly used the second iPad and triggered live drawing, so the connection was a genuine surprise. Two final sessions took place in the real settings, a kitchen area and a printer, with each participant paired with another tester rather than a teammate.

| What we found | What we changed |
| ----- | ----- |
| Freeform participant suggested alternating to facilitate cooperative and coordinate drawing | Turn-taking with a timer |
| Responses on the message board felt “very isolated… there’s a border around everything and it feels far apart” | One scrollable, zoomable grid, where tapping an empty square expands the canvas |
| Participants missed the back button and had no way to leave: “I would have loved to have a back button” | Exit buttons between every state |
| Participants skipped the instructions: “No one reads the instructions” | One short instruction card with images. |
| Observations noted that different prompts (“clock”, “owl”) made one shared picture hard | Both people get the same prompt, e.g. “a snail on a train” |
| Ethical concerns consider the implications of inappropriate content submitted. Probes also showed that content moderation needed to be implemented. | Added a community report button so users can flag inappropriate content |
| Transition into live drawing was a surprise, one participant thought the other person was prerecorded | Animation showing someone at the other tablet and a session about to begin |

Real-world testing suggested the iterations worked. One participant stopped because of the colourful design and an already full board, the other while waiting for her food. Neither knew what it was straight away, but both worked it out from the existing drawings. Both found the move into live drawing clear, and she would use it again because she is “not doing anything while I’m waiting for my food”. Both wanted to know more about their partner, such as a short chat. However, with only two real-world sessions, so we cannot yet say how often live drawing would happen by chance. Next steps include a longer deployment, an opt-in short chat after each drawing and automated content screening.  
<img width="504" height="283.5" alt="image14" src="https://github.com/user-attachments/assets/4f6b15e0-5df4-4520-925c-5d253a2ce528" />
<img width="504" height="283.5" alt="image15" src="https://github.com/user-attachments/assets/36a56564-3a76-426e-affd-77f4d241189e" />

| Team Member | Contributions |
| :---- | :---- |
| Ruby | Domain research, Preliminary and secondary interviews with 4 participants, Probe distribution & collection, Field observations, Facilitated 7 testing sessions, Testing session post-interview with 7 participants, analysis & evaluation, Google Doc documentation & organisation, Design Process Overview, Tradeshow Poster, Pitch Script |
| Ellie | Domain research, Preliminary and secondary interviews with 4 participants. Probe distribution & collection,Testing session post-interview with 7 participants, Real-World Testing with 1 Participant, Analysis & Evaluation, Facilitating testing sessions, Functional Prototype, Github Organisation and Documentation, Design Process Overview, Tradeshow Poster |
| Bianca | Domain research, preliminary and secondary interviews, interview transcript collation, analysis, and evaluation, Google Drive documentation and organisation including planning and organising meeting minutes, Design Process Overview, pitch script, Tradeshow Poster |
| Emily | Ethical Considerations Wiki, Preliminary and secondary interviews with 4 participants, Facilitating 4 testing sessions, Poster Design, content and execution. Future design opportunities.   |
| Reyana | Domain research, Preliminary and secondary interviews, Real-World Testing with 1 Participant, Analysis & Evaluation, Assisting Testing Sessions, Tradeshow Poster 





# Ethical Consideration 
## Structured using the Ethical Disclaimer canvas from Ethics for Designers (Gispen, 2017). 

### 1. The Current Situation is...
##### Campus already produces small pockets of dead time such as waiting at a printer, in a kitchen queue, between classes, where students stand near strangers with no shared activity and no low-stakes reason to interact. 
##### Our probes and interviews showed real desire and openness for spontaneous, 'whimsical' connection, but no existing format on campus channels it. We want to turn that incidental proximity into an optional, anonymous invitation to connect, without requiring students to schedule or reveal their identity to find a sense of connection.

### 2. The Stakeholders are...
##### •	Students who choose to leave a message/drawing trail on the big canvas mural/whiteboard.
##### •	Students who spontaneously interact via two different tablets at the same time that take part in Link-Up (synchronous activity).
##### •	Students who view a tablet without contributing
##### •	Other people physically nearby a tablet who did not choose to take part (bystanders)
##### •	The university (facilities, campus safety, IT, cleaners that share this space with students)
##### •	Our design team, who carry responsibility for ethical design and moderation of interaction.


### 3. Our Design Intentions are...
#### What do you want to change in the current situation, why?
##### •	Users: any student on campus -> no login required/anonymous by default
##### •	Context: two fixed physical tablets at natural waiting spots publicly on campus (e.g. printer, kitchen).
##### •	Purpose: create low-effort, low-stakes, whimsical opportunities for connection between strangers. Asynchronous and distributed via the drawing trail, and synchronous and distributed via Link-Up (spontaneous draw session).


### 4. Unethical Situations with our design
#### What dark, wrong or weird situations can you come up with? What would be really wrong?
#### What happens when it is used over a longer period of time?
#### What if it is used by the ‘wrong’ people? Or shared by different people?
#### What if it is used in a different context? Or for a different purpose? Or combined with other technology?
#### Who can access it? What happens if people hack it?

#### Situation 1: 
##### A message trail or Link-Up entry which is meant to be “anonymous” is still tied to a persistent local device/ID saved to the database. Over time it could be potentially identified to a real person through drawing style, timing or location. This undermines our promise to maintain confidentiality. 
##### Action Plan: Rotate the local ID periodically instead of fixing it to a device or time. Ensure that the database is private and ID/timestamp/precise location not easily exposed.
#### Situation 2:
##### Anonymous drawing/messaging between strangers is used to harass, insult or target other students online. The shared mural committed from other students or drawings shared in the Link-up adds risk that misuse and miscommunication can occur. This creates an unsafe space for students to engage with others and trust in interacting with our application. 
##### Action Plan: Physically, during the prototype testing and user observation, enable the team to have passive oversight and moderation. Online, the team should maintain constant oversight to remove inappropriate postings and implement a visible, easy “report a concern” button on the interface. 
#### Situation 3:
##### During the Link-Up activity, two strangers co-create one drawing, here it is unclear who kept, deleted or later have it appear in the public archive. Drawing/Message entries can also become part of a location's permanent growing history that the original author can't remove once others have drawn. The ownership and control of joint creation and layered artefact creation can be unclear.
##### Action Plan: Give both participants independent, equal rights to save or delete their own copy, neither needs the other's permission. Students who have contributed to their entry in the layered drawing have the right to delete their own entry via contacting the team, even after later contributions are added.

### 5. We take responsibility for...
#### Which situations fall within the ethical scope of the project? Why? 
##### •	Moderating public/anonymous content before and after it is visible on the platform, and giving every user a one-tap report button and become moderators too. 
##### •	Making consent visible and implemented before user interaction and content produced via the tablet. 
##### •	Letting any contributor delete their own entry, and either 'Link-Up' participant remove their own copy and independent of the other party.
##### •	Keeping the core features usable at the tablet without other phones, apps, or account required.


### 5. We do not take responsibility for...
#### Which situations are outside the ethical scope of the project? Why?
##### Which might be someone else’s responsibility?
##### •	Guaranteeing no stranger will ever be rude or unkind physically during the leaving of a trail or Link-Up session. How users act in real-time cannot be pre-screened and determined. Responsibility lies in the university's security team in handling out of control physical situations and interactions. 
##### •	Guaranteeing perfect anonymity, distinct handwriting, phrasing and timing can still make a contributor identifiable to someone who knows them. Our team will disclose this limitation clearly. 
##### •	Physical security or vandalism of the iPad itself, the team will implement measures (location on, find my ready, disclaimers etc.) If damaged, responsibly is on the user who mistreats the property. 

