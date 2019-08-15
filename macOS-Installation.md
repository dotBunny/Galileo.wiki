<iframe width="560" height="315" src="https://www.youtube.com/embed/DFvVH4wnhOg" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Step 1 – Finding The Installer

The first thing you will need to do is download the latest Galileo installation package. This can be done by visiting the [latest release]({{site.data.kb.download}}#macos) knowledge base article and choosing the macOS downloadable installer. By default, your web browser will store the downloaded file **[A]** in your local user's Download folder. 

<img src="/content/img/kb/installation/macos/step1-file.jpg" alt="Galileo Windows Installer" />

You should navigate to that folder, and double click on the installation package.

## Step 2 - The Installation Process

Upon starting the installation process, you will be greeted with a step-by-step guide. Click  _Continue_ **[B]** to start the process. Galileo requires that Mono be installed on your computer before Galileo can run. It can be downloaded directly from the Mono Project. Once you have confirmed that you have Mono installed, click _Continue_ **[C]** to proceed. You will then be presented with the <a href="{{site.data.links.eula}}" target="_blank" title="End User License Agreement">End User License Agreement</a>. We highly recommend that you read through the agreement. Click _Continue_ **[D]** followed by _Agree_ **[E]**  to confirm your acceptance of the terms included in the <a href="{{site.data.links.eula}}" target="_blank" title="End User License Agreement">End User License Agreement</a>. The guided process is now ready to install Galileo, click _Install_ **[F]** to start the installation.

<div class="row">
    <div class="col-sm-4"><img src="https://galileo.education/content/img/kb/installation/macos/step2-start.jpg" alt="Guided Installation" /></div>
    <div class="col-sm-4"><img src="https://galileo.education/content/img/kb/installation/macos/step3-readme.jpg" alt="Mono Notice" /></div>
    <div class="col-sm-4"><img src="https://galileo.education/content/img/kb/installation/macos/step4-eula.jpg" alt="End User License Agreement" /></div>
</div>

During the installation process, you may be prompted for your username/password as the installer attempts to copy Galileo to your Applications folder. Once Galileo has finished being installed, you will be presented with an option to _Close_ **[G]** the installer. 

<div class="row">
    <div class="col-sm-4"><img src="/content/img/kb/installation/macos/step5-eula-agree.jpg" alt="Agree To EULA" /></div>
    <div class="col-sm-4"><img src="/content/img/kb/installation/macos/step6-location.jpg" alt="Start Installing" /></div>
    <div class="col-sm-4"><img src="/content/img/kb/installation/macos/step7-complete.jpg" alt="Installation Complete" /></div>
</div>

## Step 3 – Activation

To activate Galileo, simply select the Activate menu option and enter the product key [H] which was emailed to you during the purchase process. Pressing _Activate_ **[I]** will contact the licensing servers and validate your installation. 

<img src="https://galileo.education/content/img/kb/installation/macos/step8-activate.jpg" alt="Galileo Activation" />

## Additional Configuration
Both activation and configuration of default process options can be set via [command line]({{ site.data.kb.command-line }}) options. This is a little trickier on macOS as the executable is buried in the application bundle. This feature is implemented to support IT deployments of Galileo, and typically of no use to the end-user.