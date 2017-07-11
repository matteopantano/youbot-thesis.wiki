Welcome to the youbot-thesis wiki!

This project was related to my Automation engineering B.Sc dissertation. For more information about I advise you to read my thesis. Here just how to set/up the environment.

# Set-up

To provide code relocation and re-usability, in this passage is presented how to properly set-up the system so everyone that would like to improve it and/or add new features is facilitated on the installation procedure. This part of the thesis is designed also for people that do not have experiences with robotics, every time a program is mentioned the footnote describes the link to follow. I suggest an intensive and careful read of the documents and links.\\\\
As pointed above the Linux distribution used is Ubuntu 14.04.5 LTS\cite{ubuntults}  in couple with ROS Indigo\cite{indigoguide}. Toward the system set up I suggest downloading packages from the GitHub repository\cite{repository} of the thesis project, only after having created the environment as explained in the following paragraph.\\\\
First step, after the download and installation of Ubuntu and ROS Indigo, is to follow the instructions in \code{tutorial\_vrep\_youbot\_ros.pdf} file, this file accompanies you through the process of V-REP installation along all the packages needed for a working YouBot environment. With the steps in the guide you will be able to create a ROS workspace, all the code downloaded from the repository than must be located into \code{/src} folder.\\\\
Then after having downloaded all the packages that are in the master folder of the GitHub repository to be able to compile the environment you must obtain \code{python-pip}\cite{pythonpip}, \code{imutils}\cite{imutils}, \code{open-cv}\cite{opencvinstall}, \code{e-band local planner}\cite{ebandlocalplanner}, \code{navigation stack}\cite{navigationstack} of ROS, \code{FlexBE App}\cite{flexbe}, \code{laser\_scan\_matcher}\cite{laserscanmatcher} and \code{cv\_bridge}\cite{cvbridge} . These tools can be obtained with the installation command of ROS:\\
\begin{lstlisting}
$ sudo apt-get install ros-indigo-[name of the package]
\end{lstlisting}
You should then place the states folder downloaded from GitHub in the right states folder that creates when you download the FlexBE app (folder is inside \code{flexbe\_behaviour\_engine}), behaviors should be autonomously detected by the app, for development purpose they are in the behaviors folder.\\\\
Some problems have been pointed out when implementing the state machine due to the in-development stage of FlexBE tool. The major one arises during the saving procedure of a new behaviour. To do so it is advisable to disconnect the state machine from the ROSservice through the Configuration panel and then save the new behaviour.\\\\
Next step to perform is to enable the depth sensor of the Kinect, some changes are needed on the simulation scene, you can find it in the GitHub repository it is called \code{youbot\_CORNERS.ttt}, so when launching simulation please use this scene as the default one. Then, it is also required some additions on the vrep code, you can find the needed changes in the guide of rgbd slam\cite{rgbd}, please pay attention to this step\cite{rgbdgithub}. Then, to complete the conversion, replace the file named \code{vrep\_youbot.launch} that you find inside \code{vrep\_youbot\_plugin/launch} with the one you find in \code{/Additions} folder of the GitHub repository.\\\\
Finally, final step is to update the URDF models that are meant to describe the system. Navigate into the following path:
\begin{flushleft}
	\vspace{0.5mm}
	\code{computer/opt/ROS/indigo/share/youbot\_description/robots}
	\vspace{1mm}
\end{flushleft}
\noindent and substitute the file \code{youbot.urdf.xacro} with the one you find in \code{/Additions} folder.\\
The code was tested in several devices so the re usability is quite confirmed, however, if something is missing during the installation please refer to the missing package and search it with a search engine, you should be able to find all the needed instructions.
