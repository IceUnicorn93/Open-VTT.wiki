This Sample Script will change the Name of the TabPage to the Name from the ConfigurationFile<br>
It will Add a few Controls for the Author, Name & Version as well as the Description of the Plugin/Script how ever you want to call it<br>
At last it will add a new Description to the Elgato StreamDeck and configures a simple Action.<br>
<br>
```//Set the Text for the TabPage to the Name in the Configuration-File
Page.Text = Config.Name;

//Setting the Page-Size so the Anchors will work
Page.Size = new Size(500, 500);
var pageSize = Page.Size;

//Adding a label for the Author
var lblAuthor = new Label();
lblAuthor.Name = "lblAuthor";
lblAuthor.Text = $"Made By; {Config.Author}";
lblAuthor.Location = new Point(pageSize.Width - 200, pageSize.Height - 200);
lblAuthor.Size = new Size(195, lblAuthor.Size.Height);
lblAuthor.Anchor = (AnchorStyles)((AnchorStyles.Bottom | AnchorStyles.Right));

//Adding a label for the Name and Version
var lblNameAndVersion = new Label();
lblNameAndVersion.Name = "lblNameAndVersion";
lblNameAndVersion.Text = $"{Config.Name} | {Config.Version}";
lblNameAndVersion.Location = new Point(pageSize.Width - 200, pageSize.Height - 170);
lblNameAndVersion.Size = new Size(195, lblNameAndVersion.Size.Height);
lblNameAndVersion.Anchor = (AnchorStyles)((AnchorStyles.Bottom | AnchorStyles.Right));

//Adding a TextBox for the Description
var tbDescription = new TextBox();
tbDescription.Name = "tbDescription";
tbDescription.Text = Config.Description;
tbDescription.Multiline = true;
tbDescription.Location = new Point(pageSize.Width - 200, pageSize.Height - 140);
tbDescription.Size = new Size(195, 135);
tbDescription.Anchor = (AnchorStyles)((AnchorStyles.Bottom | AnchorStyles.Right));
tbDescription.ReadOnly = true;

//Adding the Controls to the TabPage
Page.Controls.Add(lblAuthor);
Page.Controls.Add(lblNameAndVersion);
Page.Controls.Add(tbDescription);

//Adding a sample to the StreamDeck and Setting a Static Action
(string State, string[,] ActionDescription, List<(string Name, Action action)> PageingActions) description =
	StreamDeckStatics.CreateDescription("GitHub Sample");

description.ActionDescription[0,0] = "Test   Action";
StreamDeckStatics.ActionList.Add(("Test   Action", new Action(() =>
{
	MessageBox.Show("Hello GitHub!");
})));```