This page contains some often used scenarios like importing data or showing a progress bar.

### Changing data in the background
Long operations should be performed outside the UI context to prevent blocking the User Interface.
You start a new thread to perform the action, but before you do this, it should be prevented that events are triggered when changing the data in the thread. This is the scheme:


Starting the thread from within UI context

                        using (Utils.FrameworkDataUpdater upd = new Utils.FrameworkDataUpdater(Core))
                        {
                            _actionReady = new ManualResetEvent(false);
                            Thread thrd = new Thread(new ThreadStart(this.deleteSelectionThreadMethod));
                            thrd.Start();
                            while (!_actionReady.WaitOne(10))
                            {
                                System.Windows.Forms.Application.DoEvents();
                            }
                            thrd.Join();
                            _actionReady.Dispose();
                            _actionReady = null;
                        }


Thread method:

        private void threadMethod()
        {
            try
            {
                  //do lengthy operation and change data
            }
            catch
            {
            }
            _actionReady.Set();
        }

### Importing/Exporting data
A lot of times you have to import or export data. There are base plugins that helps you with this. Use Utils.BasePlugin.BaseImportFilter or Utils.BasePlugin.BaseExportFilter as a base class for your plugin.

From within the UI Context (most likely the Action methos, you call PerformImport or PerformExport to start your background action. To implement your import or export, you override the ImportMethos or ExportMethod.

        protected override void ImportMethod()
        {
             //perform your action
        }