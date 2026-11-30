# Quality Assurance AI Agents

There has been a recent rise in successful cyber attacks. In my Computer Security course (at BYU) we have been discussing how a lot of this is because of LLM’s. Malicious attackers wielding LLM’s are crashing through defenses that, previously, were secure enough. The aspect of coding and software companies that I find most interesting right now is security and the rise of AI. Having QA agents feels like something that is about to become incredibly necessary in the industry (or it already has).

## Research

Awardco is an employee recognition platform that is based in Utah. I talked with their VP of engineering about how they are dealing with the rise in attacks. One really interesting thing that he brought up was that an engineer had set up an agent they call Snarf (after a character in a game). Snarf was originally made because the engineer wanted to go on vacation and not have anybody bother him. So he made an agent that would field all the questions for him.

A major attack came, they were woken up early in the morning. Snarf enabled them to get it solved in less than 4 hours. Largely, it was because they were able to ask plain english (and sometimes vague) questions, and receive a clear and actionable answer.

I have also looked at several websites and github repos of different “quality assurance” agents. Snarf and Awardco were the most interesting.

## Current State of the Art

Agents are moving and progressing so quickly right now. It’s hard to say what the actual current state of the art is. There are various companies who are trying to sell quality assurance agents, and each of them have different strengths (and weaknesses) based on the model they’re using. As it stands, these agents are good at catching patterns and informing people who then have to make the more complex decisions about what needs to happen next.

## Experiments

Although I have plans to try and set up an agent for jwt-pizza, I haven’t had the chance to experiment much with this, I am kind of waiting for jwt-pizza to be in a place where I’m not too scared to mess with it (i.e. after the semester so I’m not worried about making it more difficult for me to do the last few deliverables). I was given the opportunity to go through a lot of the slack history and see how Awardco’s engineering team has used the agent. I have included some screenshots (with permission).

## What I learned

The majority of what I learned is interspersed throughout this report. Through the “experiments” (stories from the Awardco slack), I saw how necessary it is to implement AI into Quality Assurance tasks. Not only do they reduce toil, but with the scale and speed that AI gives attackers, defenders cannot keep up without also using AI. That said, it is still important to have skilled human thought. The agent can catch the patterns, but without human guidance (whether it’s good prompts or people writing the code/solving the issue) it gets stuck in a loop quickly, and can create more security flaws even as it fixes one.

![01](./CuriosityReportPictures/01.png)
![02](./CuriosityReportPictures/02.png)
![03](./CuriosityReportPictures/03.png)
![04](./CuriosityReportPictures/04.png)
![05](./CuriosityReportPictures/05.png)
