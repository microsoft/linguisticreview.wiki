## Running OTP Capture Viewer
Please make sure the tool is set up before you start reviewing the screen captures.
1. Click the "Start" button
<br>![Start Button](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPStartButton.jpg)
2. The left box shows the screen captures for reviewing, the right box has the screen capture for reference. The Issues box contains the issues that have been reported for that screenshot.
<br>![Start Page](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPStartPage.jpg)
## How to review
1. The initial state of each screen capture is "Not Reviewed". The reviewed screen captures have either "Pass" or "Fail" state.
<br>![Screen capture Status](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPReviewStatus.jpg)
2. Users cannot change the state of a screen capture once it is marked as Pass or Fail.  
3. To mark a screen capture as Pass, click √. Then, the next screen capture will be loaded.
<br>![Pass Check](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPPassCheck.jpg) 
4. If you find issues, click X to mark it as Fail. 
<br>![Fail Check](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPFailCheck.jpg)
5. When a screen capture is marked as Fail, a "NewIssue" dialog which is used to report an issue will pop up. An issue need to be filed to save the “Fail” state. The next screen capture will be loaded after the issue is submitted.
<br>![New Issue Dialog](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPNewIssueBox.jpg)
6. Review screen captures by using Previous and Next buttons will not change the screen capture states. 
<br>![Previous Next Buttons](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPPreviousNextButtons.jpg)
7. Use Zoom out and Zoom in to display the screen captures properly.
<br>![Zoom Buttons](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPZoomButtons.jpg)
## How to report issues
There are two ways to report issues you find during capture review. 
1. After clicking X, a "NewIssue" dialog will pop up. Provide a title and descriptions for the issue and click "Summit".
or
1. Click Report an issue icon in the toolbar. Report an Issue dialog will pop up. In this way, the capture state will not be changed and it will not automatically move to the next.  
2. All of the issues that are reported via this tool will be posted in the [GitHub Issues tab](https://github.com/Microsoft/linguisticreview/issues). Each issue title will be prefixed with a language and a project name; and be suffixed with a screen capture filename for easy tracking.
3. In the tool, the issues will be listed in the Issues box below the screen captures.
<br>![Issues Box](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPIssuesBox.jpg) 
### Attach screen captures to the GitHub issues 
1. You can draw and write into the screen captures
2. Then you can save the edited screen captures on your local machine (the log folder you selected when you set up the tool). It is recommended to keep the screen capture ID in the filenames. The ID is unique and can use to associate tje screen capture with the GitHub issue. 
3. OTP Capture Viewer will not attach the screen capture to issue automatically. Go to the GitHub issue, find the screen capture in the log file (the files that have the same unique ID) and attach the screen capture to that issue. 
4. Save the capture to the local machine.
5. A message will pop up when you move next before save the changes. 
### Check logs 
1. The log will be generated under the log folder you set in the Settings dialog. When set fail or pass for the captures, the below two types of Result files will be generated.  
2. The logs record the captures review result with information of  language, state, time, capture name. 
3. If the Result.csv is open when set capture state, the file will not be updated. 