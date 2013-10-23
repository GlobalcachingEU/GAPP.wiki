Some plugins only perform an action or have a dialog shown before performing an action. However, you can also create a plugin that stays active with a (child) window. An example is the Cache list or Google map. A plugin with a child windows consists at least out of two parts:
* plugin
* window

The easiest way is to derive the classes from Utils. The plugin will be derived from GlobalcachingApplication.Utils.BasePlugin.BaseUIChildWindow and the window from GlobalcachingApplication.Utils.BasePlugin.BaseUIChildWindowForm

**Important note:** Once the form is created, it should not be closed during the lifetime of GAPP! If the user closes the child window, it must not actually close, but it should be hidden. Furthermore, a hidden window should not perform actions on Core events like Core.ActiveGeocacheChanged. When the user activates the plugin (again), the window should be restored and refreshed to reflect the current status.

A typical window plugin form should look like this (you can use this as a template):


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

        private void ExampleForm_LocationChanged(object sender, EventArgs e)
        {
            if (WindowState == FormWindowState.Normal)
            {
                Properties.Settings.Default.WindowPos = this.Bounds;
                Properties.Settings.Default.Save();
            }
        }

        private void ExampleForm_SizeChanged(object sender, EventArgs e)
        {
            if (WindowState == FormWindowState.Normal)
            {
                Properties.Settings.Default.WindowPos = this.Bounds;
                Properties.Settings.Default.Save();
            }
        }
        private void ExampleForm_FormClosing(object sender, FormClosingEventArgs e)
        {
            if (e.CloseReason == CloseReason.UserClosing)
            {
                e.Cancel = true;
                Hide();
            }
        }
    }

A typical window plugin should look like this (you can use this as a template):

    public class Example : Utils.BasePlugin.BaseUIChildWindow
    {
        public const string ACTION_SHOW = "Example";

        public override bool Initialize(Framework.Interfaces.ICore core)
        {
            AddAction(ACTION_SHOW);

            core.LanguageItems.Add(new Framework.Data.LanguageItem(AttachementsForm.STR_TITLE));

            return base.Initialize(core);
        }

        public override Framework.PluginType PluginType
        {
            get
            {
                return Framework.PluginType.UIChildWindow;
            }
        }

        public override string DefaultAction
        {
            get
            {
                return ACTION_SHOW;
            }
        }

        protected override Utils.BasePlugin.BaseUIChildWindowForm CreateUIChildWindowForm(Framework.Interfaces.ICore core)
        {
            return (new ExampleForm(this, core));
        }

        public override bool Action(string action)
        {
            bool result = base.Action(action);
            if (result)
            {
                if (UIChildWindowForm != null)
                {
                    if (action == ACTION_SHOW)
                    {
                        if (!UIChildWindowForm.Visible)
                        {
                            (UIChildWindowForm as ExampleForm).UpdateView();
                            UIChildWindowForm.Show();
                        }
                        if (UIChildWindowForm.WindowState == FormWindowState.Minimized)
                        {
                            UIChildWindowForm.WindowState = FormWindowState.Normal;
                        }
                        UIChildWindowForm.BringToFront();
                    }
                }
                result = true;
            }
            return result;
        }
    }