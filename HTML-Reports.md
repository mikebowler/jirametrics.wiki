The exporter can generate a variety of reports to visualize different metrics from the data.

A html report declaration inside a project might look something like this. Documentation is sparse at the moment but most of the charts are fairly self explanatory. Try them and see what you like.

```ruby
file do
  file_suffix '.html'

  issues.reject! do |issue|
    %w[Sub-task Epic].include? issue.type
  end

  html_report do
    # Define the start and end times for all calculations
    cycletime do
      start_at first_time_in_status_category('In Progress')
      stop_at currently_in_status_category('Done')
    end

    # All reports are below. You can order them as you wish and include or not include each.
    cycletime_scatterplot
    cycletime_histogram
    throughput_chart
    aging_work_in_progress_chart
    total_wip_over_time_chart
    blocked_stalled_chart
    expedited_chart 'Critical'
    sprint_burndown
    story_point_accuracy_chart
    dependency_chart
  end
end
```