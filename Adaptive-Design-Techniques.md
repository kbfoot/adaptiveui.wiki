Welcome to the adaptiveui wiki!

There are six well known responsive/adaptive design techniques that you can use to create a UI that will flow across different devices.

**Resize, Reflow, Reposition, Replace, Reveal, Re-architect**

### Visual State Triggers

AdaptiveTrigger class has two important properties: MinWindowWidth & MinWindowHeight
Use AdaptiveTrigger with Visual State Manager to adapt UI to screens and windows sizes

`<VisualState x:Name="Normal">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="500" />
</VisualState.StateTriggers>
<VisualState.Setters>
<Setter Target="videoList.(RelativePanel.AlignLeftWithPanel)" Value="True" />
<Setter Target="videoList.(RelativePanel.Below)" Value="mainPanel" />
</VisualState.Setters>
</VisualState>
`
### Resize
Scale or stretch content dependent on window size

`<VisualState x:Name="Wide">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="720" />
</VisualState.StateTriggers>
<VisualState.Setters>
<Setter Target="mainImage.MaxHeight" Value="420" />
</VisualState.Setters>
</VisualState>
`

###Reflow
Rearrange content or information to provide an optimal layout as available space changes
The GridView control is an example of this behavior

` <GridView.ItemContainerStyle>
<Style TargetType="GridViewItem">
<Setter Property="MaxWidth" Value="300" />
<Setter Property="Padding" Value="10" />
<Setter Property="VerticalContentAlignment" Value="Stretch" />
</Style>
</GridView.ItemContainerStyle>
`
###Replace
Hide controls and make others visible depending on window size
Use AdaptiveTriggers to set visibility

` <VisualState x:Name="Narrow">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="0" />
</VisualState.StateTriggers>
<VisualState.Setters>
<Setter Target="listView.Visibility" Value="Visible" />
<Setter Target="gridView.Visibility" Value="Collapsed" />
</VisualState.Setters>
</VisualState>
`
###Reposition
Move elements of the page to better align with window size and format
`<VisualState x:Name="Normal">
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="500" />
</VisualState.StateTriggers>
<VisualState.Setters>
<Setter Target="videoList.(RelativePanel.AlignLeftWithPanel)" Value="True" />
<Setter Target="videoList.(RelativePanel.Below)" Value="mainPanel" />
</VisualState.Setters>
</VisualState>`

###Reveal
Reveal UI based on screen real estate, device functionality, or screen orientations

Using Responsiveness techniques sample from Windows Universal Samples on GitHub:
https://github.com/Microsoft/Windows-universal-samples/tree/master/Samples/XamlResponsiveTechniques

`<VisualState>
<VisualState.StateTriggers>
<AdaptiveTrigger MinWindowWidth="0" />
</VisualState.StateTriggers>
<VisualState.Setters>
<Setter Target="MySplitView.DisplayMode" Value="Overlay" />
<Setter Target="MySplitView.IsPaneOpen" Value="False" />                        
</VisualState.Setters>
</VisualState>
`
###Re-architect
Switch the user interface for a specific device size-class or orientation

Using the Master/Detail sample from Windows Universal Samples on GitHub:
https://github.com/Microsoft/Windows-universal-samples/tree/master/Samples/XamlMasterDetail

`if (AdaptiveStates.CurrentState == NarrowState) {
// Use "drill in" transition for navigating from master list to detail view
Frame.Navigate(typeof(DetailPage), clickedItem.ItemId, new DrillInNavigationTransitionInfo()); }
Else {
// Play a refresh animation when the user switches detail items.
EnableContentTransitions(); }
`







