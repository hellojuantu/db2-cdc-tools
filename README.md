# Db2 CDC tools

Set up Db2 ASN Capture on the Db2 host. Run the commands as the instance owner.
The setup script restarts the database, so schedule a maintenance window first.

1. Extract the tools from this checkout into your home directory.

   ```sh
   tar -xzf cdc_tools.tar.gz -C "$HOME"
   ```

2. Replace `SAMPLE` with your database name and run the setup script.

   ```sh
   bash "$HOME/cdc_tools/cdc_setup.sh" SAMPLE
   ```
