# Requirements

i.e. what you need to get it to work

Working version of Unity, OpenVibe installed and working. In case of using the emotive eeg, you need to have the Emotive research SDK to be able to sniff raw EEG from the headset. Project B-vr should theoretically work with other devices, but this was untested. In case you are not using the Emotive, you need to setup your own version of channel selection and acquisition server in the OpenVibe, but the Unity part is headset independent.

Unity

You need to download and start the Unity project here
You need to configure the brv_listener port in the intro scene.
OpenViBE

Then you need to download and configure OpenViBE setpu files as here
Modify it to your liking.
Conecting

In OpenViBE setup OSC senders to the IP address of the Unity runnign device.
In case you are creating new features, you need to add appropriate events and such in the unity EegOscReceiver class.
If you modified some features, you have to bind appropriate events in the Unity brv_listener class.
Setup

Emotive is connected wirelessly and setup using EMOC software. Data is recorded and processed with OpenViBE. Using of OpenViBE allows us to train various characteristics of the signal using machine learning and to do preprocessing on the data beore passing it on. Preprocessed data from Open vibe are packed in OSC packets and sent through UDP protocol over wifi to a target listening device. We coded custom .NET dll which listens to thic sommunication and binds its events to methods in Unity. Unity is interpreting these EEG features and decoding gyroscopic data to control camera movement and various parameters to modify visuals and audio in the scene.

Image of the setup