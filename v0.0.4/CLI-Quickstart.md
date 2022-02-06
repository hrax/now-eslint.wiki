# CLI Quickstart

If you already have `now-eslint` and ESLint installed, this short tutorial will show you how to get started in few easy steps.

## Step 0: Locate a directory for your reports

Let's create a new directory where you will execute the command and have the PDF report generated.

```
mkdir now-eslint-reports
cd now-eslint-reports
```

## Step 1: Create a profile for your ServiceNow instance

To be able to execute a scan you will need to create a profile for your ServiceNow instance. This will create a new directory named `.now-eslint-profiles` in your home directory where all profiles will be stored.

```
now-eslint profile quickstart
```

This will prompt you to provide URL to your ServiceNow instance, username and password that will be used to connect. See [Required instance access rights](#required-instance-access-rights) for more details.

After that the command will try to test the connection to your instance and will download the basic configuration of the tables that will be eventually scanned - all tables that contain a field of type `script`, `script_plain` or `script_server`.

## Step 2: Copy your eslint configuration is into the folder

By default ESLint will look for any eslint configuration file, in the directory you are executing command in or any of its parents. Let's copy one into our `now-eslint-reports` folder.

## Step 3: Run the report command

Now, you should be ready to run your first update set scan and generate its ESLint report. Replace `[myupdateset]` with the name of your local update set on the instance in the following command.

```
now-eslint report quickstart -t "My quickstart report" -q "name=[myupdateset]" -f quickstart-report
```

Once executed, command will look for the profile named `quickstart` that we have created earlier. It will connect to the ServiceNow instance saved in the profile and will query for all update set changes which update set matches the encoded query `name=[myupdateset]`.

After all update set changes have been identified, command will select only those that belong to any of the configured tables in the profile and will perform a ESLint scan on the configured table fields and save the results into a report file named `quickstart-report.pdf`

## Step 4: Open and read the report

The folder where you executed report command should now contain a file named `quickstart-report.pdf`. You should be able to open it in any PDF reader or locally installed browser. You will find the list of all changes that were present in the update set and their linting results.