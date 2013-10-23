Some plugins only perform an action or have a dialog shown before performing an action. However, you can also create a plugin that stays active with a (child) window. An example is the Cache list or Google map. A plugin with a child windows consists at least out of two parts:
* plugin
* window

The easiest way is to derive the classes from Utils. The plugin will be derived from GlobalcachingApplication.Utils.BasePlugin.BaseUIChildWindow and the window from GlobalcachingApplication.Utils.BasePlugin.BaseUIChildWindowForm

**Important note:** Once the form is created, it should not be closed during the lifetime of GAPP! If the user closes the child window, it must not actually close, but it should be hidden. Furthermore, a hidden window should not perform actions on Core events like Core.ActiveGeocacheChanged. When the user activates the plugin (again), the window should be restored and refreshed to reflect the current status.

A typical window should look like this:
    public partial class ExampleForm : Utils.BasePlugin.BaseUIChildWindowForm
    {
        public const string STR_TITLE = "Example";

        public ExampleForm()
        {
            InitializeComponent();
        }

        public ExampleForm(Framework.Interfaces.IPlugin owner, Framework.Interfaces.ICore core)
            : base(owner, core)
        {
            InitializeComponent();

            if (Properties.Settings.Default.UpgradeNeeded)
            {
                Properties.Settings.Default.Upgrade();
                Properties.Settings.Default.UpgradeNeeded = false;
                Properties.Settings.Default.Save();
            }

            if (Properties.Settings.Default.WindowPos != null && !Properties.Settings.Default.WindowPos.IsEmpty)
            {
                this.Bounds = Properties.Settings.Default.WindowPos;
                this.StartPosition = FormStartPosition.Manual;
            }

            SelectedLanguageChanged(this, EventArgs.Empty);
            core.ActiveGeocacheChanged += new Framework.EventArguments.GeocacheEventHandler(core_ActiveGeocacheChanged);
        }

        void core_ActiveGeocacheChanged(object sender, Framework.EventArguments.GeocacheEventArgs e)
        {
            if (this.Visible)
            {
                UpdateView();
            }
        }

        protected override void SelectedLanguageChanged(object sender, EventArgs e)
        {
            base.SelectedLanguageChanged(sender, e);
            this.Text = Utils.LanguageSupport.Instance.GetTranslation(STR_TITLE);
        }

        public void UpdateView()
        {
            if (Core.ActiveGeocache != null)
            {
            }
            else
            {
            }
        }

        private void AttachementsForm_LocationChanged(object sender, EventArgs e)
        {
            if (WindowState == FormWindowState.Normal)
            {
                Properties.Settings.Default.WindowPos = this.Bounds;
                Properties.Settings.Default.Save();
            }
        }

        private void AttachementsForm_FormClosing(object sender, FormClosingEventArgs e)
        {
            if (e.CloseReason == CloseReason.UserClosing)
            {
                e.Cancel = true;
                Hide();
            }
        }
    }