This portion of the config is the same, whether you're dumping raw data or generating HTML

# Create your project configuration

Create the file config.rb file and put a configuration in it like the one below.

```ruby
Exporter.configure do
  # target_path sets the directory that all generated files will end up in.
  target_path 'target'

  # jira_config sets the name of the configuration file with jira specific authentication
  jira_config 'improvingflow.json'

  project do
    # the prefix that will be used for all generated files
    file_prefix 'sample'

    # All the jira specific configuration for this project is in this block. 
    # It will apply to all file sections.
    download do
      project_key 'SP'
      board_id 1
    end

    # All the configuration for one specific output file. There may be multiple file sections.
    file do
      file_suffix '.csv'

      # This is where we massage the data before export. If we want to remove all epics
      # and sub-tasks, do it here. If 
      issues.reject! do |issue|
        %w[Sub-task Epic].include? issue.type
      end

      columns do
        write_headers true

        date 'Done', currently_in_status_category('Done')
        date 'Start', first_time_in_status_category('In Progress')
        string 'Type', type
        string 'Key', key
        string 'Summary', summary
      end
    end
end
```

## Top level config ##

In the top level of the config file, you can have multiple projects and can set the locations of the target path and jira configuration file.

Putting an x in front of project will cause that project to be ignored.

```ruby
Exporter.configure do
  target_path 'target'
  jira_config 'improvingflow.json'

  project do
    # ... project 1 ...
  end

  project do
    # ... project 2 ...
  end

  xproject do
    # ... ignored project ...
  end
end
```

What if you need to have different target paths or jira config for different projects? Each project will find the preceeding settings and use those so you can redefine them at any time and the subsequent projects will use the new settings.

```ruby
Exporter.configure do
  target_path 'target'
  jira_config 'improvingflow.json'

  project do
    # ... project 1 ...
  end

  target_path 'target2'
  jira_config 'other.json'

  project do
    # ... project 2 using different target and jira config ...
  end
end
```

## Project configuration ##

The **file_prefix** will be used in the filenames of all files created during download or during the export.

The **download** section contains all the information specific to the project in Jira. There can only be one of these.

The **file** section contains information specific to the output file we're going to create. There can be multiples of these, if we're generating multiple different files.

```ruby
project do
  file_prefix 'sample'

  download do
    # ...
  end

  file do
    # ...
  end
end
```

## Download configuration ##

If you specify one or more of **project_key**, **filter**, or **rolling_date_count** then the program will generate a JQL statement for you and will use that. If you pass in a JQL statement then it will ignore all of the previous values and use only that.

It's unlikely that you would want to specify both a **project_key** and a **filter** although you can, if you really want.

The **rolling_date_count** indicates how many days back we're looking for files. For example, if we say "rolling_date_count 90" then we're retrieving any items that have closed in the last 90 days. We always return items that are still open, regardless of date. If this field isn't specified then we retrieve all issues that have ever been in this project and that's usually undesirable.

If you specify a **board_id** then we do an extra request to Jira to query information about that board. This is neccessary if you want to work with status categories, for example.

If exactly one board id is specified then it isn't necessary to specify any of project_key, filter or jql. We'll look at the configuration for that board and use it's filter. If you do specify any of those then we'll use that instead.

```ruby
download do
  project_key 'SP'
  filter 'filtername'
  rolling_date_count 90
  board_id 1
end
```

## File configuration ##

This section contains information about a specific file that we want to export.

**file_suffix** specifies the suffix that will be used for the generated file. If not specified, it defaults to '.csv'

The **columns** block provides information about the actual data that will be exported.

**only_use_row_if** is a bit of a hack to exclude rows that we don't want to see in the export. For example, sometimes we only want to write a row if it has either a start date or an end date or both. We could use this to exclude the row unless one of those values is present.

The full list of issues is made available in the **issues** variable so it's possible to do things like exclude issues we don't want. The sample below is excluding any issues that are either epics or sub-tasks. We'll often use it to exclude specific issues that we know have bad data.

```ruby
file do
  file_suffix '.csv'

  issues.reject! do |issue|
    %w[Sub-task Epic].include? issue.type
  end

  only_use_row_if do |row|
    row[0] || row[1]
  end
end
```
