## Running OTP Capture Viewer
Please make sure the tool is set up before you start reviewing the screen captures.
1. Click the "Start" button
<br>![Start Button](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPStartButton.jpg)
2. The screenshot for reviewing in on the left, the right screenshot is for reference. The Issues box contains the issues that have been reported for that screenshot.
<br>![Start Page](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPStartPage.jpg)
## How to review
1. The initial state of each screenshot is "Not Reviewed". The reviewed screenshots have either "Pass" or "Fail" state.
<br>![Screenshot Status](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPReviewStatus.jpg)
2. Users cannot change the state of a screenshot once it is marked as Pass or Fail.  
3. To mark a screenshot as Pass, click √. Then, the next screenshot will be loaded.
<br>![Pass Check](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPPassCheck.jpg) 
4. If you find issues, click X to mark it as Fail. 
<br>![Fail Check](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPFailCheck.jpg)
5. When a screenshot is marked as Fail, a "NewIssue" dialog which is used to report an issue will pop up. An issue need to be filed to save the “Fail” state. The next screenshot will be loaded after the issue is submitted.
<br>![New Issue Dialog](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPNewIssueBox.jpg)
6. Review captures by using Previous and Next buttons will not change the capture states. 
<br>![Previous Next Buttons](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPPreviousNextButtons.jpg)
7. Use Zoom out and Zoom in to display the screenshots properly.
<br>![Zoom Buttons](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPZoomButtons.jpg)
## How to report issues
There are two ways to report issues you find during capture review. 
1. After clicking X, a "NewIssue" dialog will pop up. Provide a title and descriptions for the issue and click "Summit".
or
1. Click Report an issue icon in the toolbar. Report an Issue dialog will pop up. In this way, the capture state will not be changed and it will not automatically move to the next.  
2. All of the issues that are reported via this tool will be posted in the [GitHub Issues tab](https://github.com/Microsoft/linguisticreview/issues). Each issue title will be prefixed with a language and a project name; and be suffixed with screen a capture filename for easy tracking.
3. In the tool, the issues will be listed in the Issues box below the screen captures.
<br>![Issues Box](https://github.com/Microsoft/linguisticreview/blob/master/images/OTPIssuesBox.jpg) 
### Attach capture for issue 
1. OTP Capture Viewer will not attach the capture to issue automatically. Open the issue and attach the capture in the GitHub. 
2. Edit capture before attach to issue. 
3. Save the capture to locale. Suggest keeping the capture id when rename it. The ID is unique and can use to track. 
4. A message will pop up when you move next before save the changes. 
### Check logs 
1. The log will be generated under the log folder you set in the Settings dialog. When set fail or pass for the captures, the below two types of Result files will be generated.  
2. The logs record the captures review result with information of  language, state, time, capture name. 
3. If the Result.csv is open when set capture state, the file will not be updated. 