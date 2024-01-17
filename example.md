```ruby
if status_id == 7 and custom_field_value(18) == ''
    self.custom_field_values = { '18' => Time.now.strftime("%Y-%m-%d") }
end

if tracker_id != 7 and tracker_id != 8 and due_date.nil? and !parent_issue_id.nil?
    vpis = Issue.find_by_id(parent_issue_id)
    while vpis.due_date.nil? and !vpis.parent.nil? and !vpis.parent.id.nil? do
        vpis = Issue.find_by_id(vpis.parent.id)
    end
    if !vpis.due_date.nil?
        self.due_date = vpis.due_date
    end
    #Rails.logger.info "nomadli=> due: #{due_date}  parent: #{vpis.due_date}"
end
```