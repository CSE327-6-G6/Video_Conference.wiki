# Chapter 1

## Introduction
Video conferencing boosts productivity saves time, reduces travel expenses, and overall promotes collaboration. The advantage of video conferencing is the ability to facilitate all of those benefits without requiring constant travel for face-to-face communication. 

### 1.1 Purpose 
We are exclusively interested in its application in **Education**, **Small Business**, and **Startups**. We want to create a cross-platform application for provides basic and advanced features which is flexible enough to be used in the above-mentioned scenarios.

### 1.2 Intended Audience
This document is intended for:

* Project Manager
* Developers
* QA

### 1.3 Intended Use
* **Project Manager**: This document will help the project managers to structure and
organize his/her team. So that the project can be completed on time and also meets
all the requirements.
* **Developer**s: This document will help the developers to focus on the portion of the
work according to priority. Developers can use the document as a reference to do the
work perfectly. This enhances the productivity of the developers.
* **QA**: This document will help the testing team to test the product efficiently and
perfectly. Finding bugs will be much easier using this document as a reference.

### 1.4 Product Scope
We are building this application to help people communicate among themselves. Users can
make a voice call, video calls, messaging, etc through our application.
* Using this application users can enhance their productivity by saving time.
* Reduces travel expenses.
* Helps people to collaborate among themselves easily and quickly.
* To ensure seamless workflow during this pandemic video conferencing is a must-have tool.
* Perfect fit for educational institute, small businesses like startups.
* Communication is just a fingertip away

# Chapter 2

## Overall Description

### 2.1 User Classes and Characteristics
This product will be used by mainly small businesses and Education institutions. Users can be classified as follows:

* **Admin**: This class of user is the one who is responsible to manage this product for their institution. They are the ones who will set the rules and restrictions.

* **Host**: This class of users will conduct the actions at a conference. They will have certain controls that will be authorized by the admins.

* **General User**: This class of users will be able to join the host and lack restrictive controls over the conference. 

**N.B** General Users can be hosts of their own conference but will lack some of the enterprise-level features.

### 2.2 User Needs
The needs of users in this platform vary. We have classified the needs as follows:

**Admin**:
* able to monitor the host
* Can put restrictions such as the host can't use the app for personal purposes.
* Access all files and histories
* Can restrict any other users, including the host.

**Host**:
* Initiate a Conference call
* Can restrict participant
* Can mute any user
* Can create a taskbar
* Access chat history
* Record sessions
* Attendees can't record without host's consent

**General User**:
* Control microphone and video call
* View other participants
* Can Ask questions on the chatroom
* Can download and upload files

**N.B** Host is an extended class of the General User class. All the feature of general user applies to the host. 

### 2.3 Operating Environment
The system will be based on a serverless architecture namely GCP. The scalability of such an architecture ensures our system can handle customers and they grow. Moreover, we do not need to maintain computational servers and CND's for low latency service. The cost of maintenance reduces significantly and so does efficiency.

Moreover, this allows us to heavily invest in designing a cross-platform solution maximizing our reach. Using FLutter as our base framework, we will be able to build native versions for Android, IOS/MAC, WEB, Linux, and Win10 versions. This initiative further opens up the opportunity for platform integration and thus adding convenient features to the platform. 

### 2.4 Constraints
This product is based on serverless architecture. Therefore, some of the constraints are:  
**From a business perspective**  
* Reduced overall control.
* Vendor lock-in requires more trust for a third-party provider.
* Additional exposure to risk requires more trust for a third-party provider.
* Security risk.
* Disaster recovery risk
* Cost is unpredictable because the number of executions is not predefined
 
**From a developer perspective**
* Immature technology results in component fragmentation, unclear best-practices.
* Architectural complexity.
* The discipline required against function sprawl.
* Testing locally becomes tricky.
* Significant restrictions on the local state.
* Execution duration is capped.
* Lack of operational tools 

**From a user perspective**
* Unless architected correctly, an app could provide a poor user experience as a result of increased request latency.

### 2.5 Assumptions
* User may know English
* User may have a good quality internet connection.
* User has a bandwidth which is sufficient for the video quality and a number of users in the conference.
* User internet latency is less than 100ms
* User device has screen resolution must be at least 1280 x 720 pixels. For the best video quality, we recommend 1920 x 1080 pixels.

# Chapter 3
## Requirements

### 3.1 Functional Requirements
* **Profile**: Users are the main focus on this platform. User invites, permissions and status will vary significantly while using this application. This needs to be designed as intuitively as possible.  
>**As a** User  
**I want to** have a profile  
**So that, I can** be discovered in the platform  
**Confirmation/Acceptance**: 
>* Users can have a profile
>* Users can invite attendee
>* Users can initiate personal conversations.
>* Users will be shown active when online.

* **Rooms**: Rooms will dictate the type of conversations and user statues. Users will be able to create, invite, and join rooms. Rooms for a video conference can be created for an attendee number form 2-50(approx) for free and will scale with paid options.
>**As a** User  
**I want to** initiate conversations with different individuals or groups  
**So that**, I can attend my courses/ collaborate with teams.  
**Confirmation/Acceptance**:  
>* Users can create rooms.
>* Users can be invited to join.
>* Users can specify the type of conversation(audio/video/chat).

* **Video Call**: Users will be able to initiate video calls.  
>**As a** User  
**I want to** initiate a video conference,   
**So that**, I can conduct Classes/Meetings Online  
**Confirmation/Acceptance**:  
>* Users can leave the video call.
>* Users can mute/unmute their microphones.
>* Users can activate/deactivate the webcam
>* Users can share files.
>* Users can give presentations.
>* Users can chat.

* **Audio Call**: Users will be able to initiate audio calls.
>**As a** User  
**I want to** initiate an audio conference for education/business purposes.  
**So that, I can** establish strong communication with my team/students be it individually or in groups.  
**Confirmation/Acceptance**:
>* Users can cut the audio call.
>* Can start an audio call.
>* Users can give presentations.
>* Users can mute/unmute their microphones.
>* Users can activate/deactivate the webcam.
>* Users can share files.
>* Users can chat.
>* Users can't mute other's microphones.

* **Messaging**: Users will be able to send and receive text messages.  
>**As a** User  
**I want to** send a message  
**So that, I can** communicate with people quickly and shortly.  
>**Confirmation/Acceptance**:  
>* Users will be able to send and receive text messages.
>* User has to type a particular message and press send in order to send the
message.
>* User will get 640 characters to send in a single message.
>* If the character limit is being crossed, it’ll just show up as two distinct
messages.
>* All the sent and received messages will be stored as a conversation for the
users.
>* Users can forward messages to others.
>* Users can send or receive messages to or from a group of people.
>* User can react to messages i.e like, love, sad reaction to the messages. 

* **File Sharing**: Users will be able to share files with each other and in groups.  
>**As a** user  
**I want to** share files with other people.  
**So that, I can** send documents, photos, etc. to other people.  
**Confirmation/Acceptance**:  
>* User can send documents, photos, etc to other people.
>* Maximum size limit for the file to be shared is 100 MB.
>* Users can share multiple files on a single message within the size limit.
>* All the sent and received files will be stored as a conversation for the users.
>* Users can react to the shared files just like the messages.
>* User can forward the shared files to others.
>* Users can share a file or a group of files to a group of people.

* **Contacts**: Users will be able to invite, add, edit, delete and search in contacts.
>**As a** User 
**I want to** have contacts.  
**So that, I can** initiate communication with people easily and quickly.  
Confirmation/Acceptance:
>* User will able to save the contact.
>* User will able to edit the saved contact.
>* Users can save photos for individual contact.
>* User will able to communicate directly from recently contacted people.
>* Users can create group from selected contacts.
 
* **Scheduling**: Users will be able to create schedules for conferences.
>**As a** User   
**I want to** schedule a meeting.  
**So that, I can** remind, call, share files at a specific time.  
**Confirmation/Acceptance**:  
>* Users can set a meeting date and time.
>* Users can invite people to the meeting.
>* User will be reminded of the meeting time.
>* User can notify if more than one meeting held at the same time.

### 3.2 Non Functional Requirements
* **Security**: Conferences should be exposed publicly and uninvited members should not be able to join.
* **Age-Restrictions**: As this platform is aimed toward students, a subsystem for obscene distinctions needed to be builtin. Such a system will analyze all public conferences and chats (aimed at class conferences).
* **Low Latency**: As it is a virtual presence platform, we must ensure low latency as possible keeps the quality intact.

      
