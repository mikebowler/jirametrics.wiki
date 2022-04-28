The exporter can generate a variety of reports to visualize different metrics from the data.

Inside a File block

```ruby
file do
  file_suffix '.html'

  issues.reject! do |issue|
    %w[Sub-task Epic].include? issue.type
  end

  html_report do
    cycletime do
      start_at first_time_in_status_category('In Progress')
      stop_at currently_in_status_category('Done')
    end
    cycletime_scatterplot
    cycletime_histogram
    throughput_chart
    aging_work_in_progress_chart
    total_wip_over_time_chart
    blocked_stalled_chart
    expedited_chart 'Immediate Gating'
  end
end
```