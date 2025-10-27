User testing, Prototyping and Interviews:
# Brainstorming


# Prototype 1 
![IMG_5989](https://github.com/user-attachments/assets/ea4a6a88-269a-4f0e-8bda-acd7e6723732)

![IMG_5958](https://github.com/user-attachments/assets/ee4d5e28-71b7-4ad0-baa6-184192d0bd66)

![20250910_174639](https://github.com/user-attachments/assets/4b14669f-161f-4751-a62c-370e7bd6058c)



## Prototype Description

We are building **paired interactive aprons** that let two people (friends, family, etc.) stay socially connected through cooking. Each apron has a **camera, microphone, and speaker**, so wearers can see and talk to each other in real time while preparing food, even from different kitchens.

The aprons include:

- **ESP32 + Arduino control system**: Handles communication, sensor input, and audiovisual streaming.  
- **Camera + Mic + Speakers**: Capture and transmit audio-video feeds between users.  
- **Pressure Sensors**: Detect when the apron is worn, triggering interaction.  
- **LED Strips along the hem**: Act as a **shared progress tracker and ambient display**. Every time a user cooks wearing the apron, a new LED on *both aprons* lights up. The color of the LED reflects the wearer’s identity. Over time, the apron becomes a visual record of each person’s cooking activity. If one person cooks more often, their color begins to dominate both aprons, creating a playful sense of shared accountability and friendly competition.  

## Purpose

This prototype turns cooking into both a **communication channel** and a **ritual of shared presence**, even when physically apart. The audiovisual features make it feel like cooking together, while the LED mechanic makes long-term patterns of activity visible, reinforcing bonds through collaboration, play, and a subtle “who’s cooking more” dynamic.

## Testing Plan

### Objectives
Through user testing, we aim to investigate the following aspects of the prototype
* How well does it enable the ‘expert’ to share their knowledge
* How well can the ‘learner’ understand the expert?
* How confident does the learner feel following and implementing instructions - through audio and video?
* How much clarification is required for instructions 
* Do users naturally talk and share what they are doing? Or do they carry out their cooking tasks individually?
* How much did it make them feel more connected to home?
* How much did they feel like they were cooking with a parent/child?
* Haptics/Lights - How did you interpret those things?
* When did you feel like there was the strongest conversational connection?
* Did you feel invited to participate?
* What meanings are people finding?
* How can haptics/lighting be attuned to better reflect / support connection and unique interaction
* Celebrate / evaluate the novel interesting things

### Considerations
The first round of testing will not be conducted in a kitchen environment as our focus at this stage is on exploring the expert-learner communication dynamic, rather than replicating the full context of cooking.

Because the session is being run outside of a kitchen, we designed a safe, non-food related task (paper plane folding) that still requires one participant to demonstrate, explain and guide while the other follows instructions. This allows us to follow the patterns of explanation, clarification and shared activity without the risks of a kitchen setting at this stage.

Objectives relating to family dynamics, home connection and parent-child specific relationships will be examined in future context-specific testing rounds with more targeted participant groups. For this stage, participants with no familial connection were recruited to prioritise access to participants and move forward quickly with our first prototype.


### Testing Procedure
1. Explain what the prototype is, how it works and what we are testing (~1 min)
2. Equip them with aprons — cameras turned on (~0.5 min)
3. Participants will aim to fold the same paper plane
4. After conducting testing and planes are folded, team members will interview the participants to extract values and how our social/ mobile objectives have been met.


## User Testing: Session 1
<img width="1025" height="684" alt="User Testing - Round 1" src="https://github.com/user-attachments/assets/52453dda-aa94-4011-b481-1a05eb2551f8" />

### Observations

### Interview Results
* The height of the camera should be adjustable based on the user.
* Further research should focus on kitchen bench heights.
* Both the beginner and the expert were able to generate similar final products.
* Both participants reported the goal of making the plane was successful and the solution facilitated this.
* The beginner's camera was in an incorrect position. This limited ability of the expert to provide guidance.
* The apron is an effective item to place the camera on.


### Interview Transcripts
**Interview with 'Expert' Participant**

![Ming - Transcript (1)](https://github.com/user-attachments/assets/b9f1fe70-e65f-464d-b91f-dba26287d0f7)
![Ming - Transcript (2)](https://github.com/user-attachments/assets/37a82fed-503f-4104-a418-722010ec44dd)
![Ming - Transcript (3)](https://github.com/user-attachments/assets/4611735b-418c-4f51-a1e9-4b3227fd779a)

**Interview with 'Learner' Participant**

<img width="543" height="627" alt="Screenshot 2025-09-23 at 10 59 10 AM" src="https://github.com/user-attachments/assets/289239ea-8dcc-4b8f-b5e5-db2644a19bec" />

# Prototype 2

## Purpose

The purpose of this prototyping round is to explore the social aspects of the experience, particularly how family members/friends connect and feel while cooking together in their own context specific kitchen environments. 

## Systems Diagram
<img width="455" height="256" alt="Systems Diagram - Draft-01" src="https://github.com/user-attachments/assets/b579d68c-e5da-4d35-ae50-877bb8b0ccb4" />

### Technical Description

Each apron integrates an **ESP32 microcontroller** connected to a **breadboard** that distributes power, ground, and analog signals to peripherals.  

- **Input Devices**:  
  - **Camera** streams video to the paired user’s apron and optional mobile interface.  
  - **Microphone** captures audio for two-way communication.  
  - **Pressure sensors** embedded in the fabric detect when the apron is worn.  

- **Output Devices**:  
  - **Speakers** play incoming audio from the paired user.  
  - **LED strip** along the apron hem illuminates based on cooking activity. Every session lights a new LED, and color dominance shifts depending on which user cooks more often.  

- **Communication Layer**:  
  - ESP32 modules on both aprons handle **Wi-Fi communication**, sending audio-video feeds and sensor states between users.  
  - Data flows bidirectionally, ensuring both aprons update in sync.  
  - A **mobile web interface** provides live camera feed access when needed.  

This setup creates a **networked, mirrored system**, where activity on one apron directly updates the paired apron in real time.

## Testing Plan

### Objectives
Through user testing, we aim to investigate the following aspects of the prototype
* Connection to each other 
* Communication at a distance
* Novel means of connection
* How communication methods are affected my wearables
* How well the wearable integrates into the space

### Considerations
As this testing session takes place in a real kitchen environment, it is important to account for potential safety risks such as hot surfaces, spills, sharp objects and limited space. To manage these risks, we cleared unnecessary items from the workspace, avoided the use of active heat sources monitored the entire session.

### Participants
State basic demographic info of each participant and the relationship between them - e.g. parent/child. 

### Test Environment
Explain where this testing session is taking place - in a kitchen????

### Testing Procedure
1. Explain what the prototype is, how it works and what we are testing (~1 min)
2. Equip them with aprons — cameras turned on (~0.5 min)
3. Team member will show the expert a tutorial on jullienning carrots (e.g. a youtube video).
4. Participants will aim to both jullienne carrots, with the expert guiding the learner. 
5. After conducting testing and planes are folded, team members will interview the participants to extract values and how our social/ mobile objectives have been met.

### Data Collection
Things to look out for in the observations. Record notes

### Follow up questions
* How much did it make you feel more connected to the other person?
* How much did it feel like you were actually cooking together?
* How motivated were you by the lights to engage in the cooking activity?
* How did the light celebration sequence make you feel?
* Did you feel invited to participate? Why/Why Not?
* Compared to a traditional facetime call, did your kitchen environment feel any more/less cluttered by our system?
* How well were you able to focus on completing your cooking task with the addition of the apron and screen?
* How did wearing the body cam apron make you feel immersed in the experience?

Learner questions
* Would you describe this as a positive learning experience?
* Did you feel overwhelmed or stressed while trying to complete the activity? Why/why not?

Expert questions
* How well did you feel like you were able to convey your knowledge? What were the most effective/least effective techniques?
* How well did you feel like your partner was able to understand you? Did they struggle with any steps in particular?

### Testing Procedure
1. Explain what the prototype is, how it works and what we are testing (~1 min)
2. Equip them with aprons — cameras turned on (~0.5 min)
3. Give them their piles of ingredients
4. Get the 'Master' to instruct the 'Apprentice' on how to make a sandwich (of their own design)
5. Once the sandwiches are completed, get the 'Master' to instruct the 'Apprentice' on how to Julienne a carrot
6. Afterwards, interview the participants to extract values and how our social/ mobile objectives have been met.


## User Testing: Session 2
![IMG_0028](https://github.com/user-attachments/assets/7511c290-8c46-4bfe-8b6f-8150ee130c0f)


### Observations

### Interview Results
## Social:

* Teacher did not feel more connected to the other person; it just felt like talking over the internet.
* Apprentice felt slightly more connected through learning how the other person wants instructions interpreted and developing shared understanding through correction.
* Teacher emphasised that cooking together remotely is fundamentally different from physical copresence; being in the same room would be "so much easier."
* Apprentice found it felt like "following someone's actions and waiting for them to do stuff" rather than genuine cooking together.
* Apprentice identified lack of immediate feedback as a major challenge; couldn't just look over his shoulder to see what the teacher was doing.
* Missing facial feedback was significant for Apprentice; "being able to see his facial feedback, like how he is reacting to what I'm doing would be so telling."
* Teacher found he could convey knowledge "quite easily" through talking and showing, though acknowledged side by side would be easier.
* Teacher completely forgot the lights existed until taking off the apron; zero motivational or awareness impact during the experience.
* Apprentice viewed LEDs as external compliance motivation rather than intrinsic; would use it to "keep my Mum off my back so that she wouldn't harass me to stop eating pizza."
* Teacher felt "nothing at all" in response to the light celebration sequence.
* Apprentice's response to celebration was unexpectedly negative; made him feel "like killing someone else."
* Teacher would not join without explicit invitation; too anxious to participate spontaneously even seeing the other person cooking.
* Apprentice would "jump on" if he saw someone cooking because wouldn't want to "leave my boy hanging"; even more motivated if family/parents were cooking.
* Apprentice had an overall positive learning experience; "I learned that cooking isn't actually that bad if you're with someone."
* Knowledge transfer functionally worked; tasks were successfully completed.

## Mobile:

* Apprentice found the apron "good" and said it "kept me in the frame of mind that I was with someone"; positive immersion effect.
* Both users found camera angling "a bit fidgety" and required conscious adjustment during cooking.
* Main distraction for both was making sure the camera was angled correctly for the other person to see.
* Visibility issues caused minor task errors; Apprentice cut carrot into halves rather than thirds because he couldn't see Teacher's third carrot part.
* Beyond camera adjustment, neither user found the system significantly distracting from the cooking task itself.
* Both users were able to focus on completing cooking tasks relatively easily despite the technology.

## Usability:

* Teacher hated wearing the vest; found it "weird and clunky" with a phone hanging off his chest "for no reason."
* Teacher explicitly stated a tripod would have been more convenient than the apron.
* Teacher felt the constant weight around his neck reminded him he was in a call but didn't make him more immersed positively.
* Teacher found the system made the environment MORE cluttered than traditional FaceTime.
* Apprentice "fucking hates" video calling and found the system "a bit worse" than phone calls.
* Apprentice found it "easy enough to follow along" with a friend and was not stressed or overwhelmed.
* Teacher's partner (Apprentice) successfully completed all requested tasks despite the remote format.
* Apprentice noted difficulty would be "about the same" with family depending on which family member.
* Teacher acknowledged a more complicated task might have presented more difficulties.





