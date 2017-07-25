While there are a lot of things to consider when working with HL7, there are some general rules to understand at a start. For a more complete look at HL7, here are some links to check out:
 - <http://www.hosinc.com/products/interfaces/interface_documentation.htm>
 - <http://www.hl7.org/>
 - <https://blog.interfaceware.com/understanding-hl7-messages/>

Format of a HL7 message (note some of the fields have been redacted to maintain PHI standards):

    MSH|**^~\&**|INTERLINK||ONCOEMR||20170301165613||ADT^A08|3920337|P|2.3|||AL|AL
    EVN|A08|20170301165613||01
    PID|||||**Example^Name^T**||||||||||
    NK1|REDACTED
    PV1|1|O|^^^43^^^^^Liliha||||^^^^|^^^||||||||||**Active**||**Commercial^Something&Smaller^Else**||||||||||||||||||||||||||$2194.89|$9620.62|^0||||
    GT1|REDACTED
    IN1|REDACTED
    IN2||||||||||||||||||||||||||||||^0.0000|||||||||||||||||||||||||||||||||(123)456-7894|||||||

Messages are separated into several smaller sections of organization.
At the highest level going down:
 - **Message**: The entire block of code, when breaking up several messages use MSH as a deliminator.

 - **Segment**: Each line of message, roughly denoted by 3 uppercase alpha-numeric characters and a pipe. To find the official list of segments and their uses, please see: <http://hl7-definition.caristix.com:9010/HL7%20v2.5.1/segment>. Note that while there is an official list of segments, often time in practice these are not used to their standard and there are other "custom segments" that are used when a good official representation does not exist. Custom segments generally have the format Z**, an example being: `ZBI`

A Note before moving on, the first section of characters ( |^~\& ) after MSH ( Message Header )  are the delimiting characters and are used to define what will be use to separate the remainder of sections of the message. 
 - **Delimiting  Characters**:
     - The first character, here |, denotes **Field** separation.
     - The second character, here ^, denotes **Component** separation. 
     - The third character, here ~, denotes **Repetition** separation.
     - The fourth character, here \\, denotes the escape character, typically used to to escape the other delimiting characters.
     - The last character, here &, denotes **Sub component** separation.

 - **Field**: The first layer where data can live. Fields all have an expected definition, to maintain some semblance of readability. For example the word "Active" in the above message would be referenced as _PV1.18_ (Patient Type).

 - **Component**: Breaks down the field into smaller chunks. A good example is Patient Name, which can located in PID.5. Patient name is broken down into patient first name, patient last name and so on. These are referenced with the component that they are in starting at 1. For example "Example" in the above message would referenced as _PID.5.1_

 - **SubComponent**: Breaks down the component into smaller chunks. These are fairly rare, but they are the same concept as the components are to the fields. These are referenced in a similar way, for example the word "Something" in the message above would be reference in _PID.5.1.1_

 - **Repition**: Some sections of the message need to repeat in order to properly convey the necessary information. The most common example of this is phone number. A List of phone numbers would all be in PID.19.1. Each individual number would be reference like PID.19.1[0], PID.19.1[1] etc.