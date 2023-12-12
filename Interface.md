**Authors:** Hyacinth Abad, Mohamed Abdullahi
# User-Interface
## Main Menu
This is the first page the user will be greeted with. The user will have the options of:
1. Settings
2. Editor
3. Profile

![image](https://github.com/Arnaud-ODU/CS411-Crystal-CrossFade/assets/88407117/5dc08bc4-39e0-4967-9937-05ee1eb43fcb)
## Editor Page
This will be what the user will see once they click the editor button on the main menu. The user will have access to:
1. Import/Export Files
2. Manual Editing of Note Features
3. Beam Correction
4. Music Sheet Viewer

![image1](https://github.com/Arnaud-ODU/CS411-Crystal-CrossFade/assets/88407117/a3043a14-a63a-4e76-a230-239a1be17c29)

# BackEnd Auto-Correction
The architecture of the CrossFade prototype begins with live audio inputs from a microphone or music files such as an audio file, MusicXML, or a MIDI file. The libmusicxml and pymusicxml are different types of softwares that allow MusicXML files to be inputted. These inputs are directly inputted into a personal computer or a laptop that contains the CrossFade application. Yaafe and SuperPowered are programs that will be used to interpret the audio and utilize its transcription error correction features. Artificial intelligence models such as TensorFlow and mlpack are then used to identify possible transcription errors and suggest transcription edits. C++ and Python are the main languages that will display the GUI on the PC, including a main menu options of inputting live audio/audio files or transcription correction. After the audio is transcribed, the program outputs a MIDI file of the audio and a transcription sheet music. With the sheet music, the A.I. models mentioned before can identify errors in transcription and suggest edits. The users also have an option to correct the transcription themselves instead of accepting the A.I.-suggested edits. The diagram shown in Figure 3 shows the major functional components of the CrossFade prototype including the hardware and software architectures. 
![image](https://github.com/Arnaud-ODU/CS411-Crystal-CrossFade/assets/91424587/171d88ee-18ff-4d4b-8af7-eaf7ae5f9803)
