Nên ưu tiên dùng @PreAuthorize.

Vì yêu cầu:

Chỉ người tạo task hoặc PO mới được xóa task

không chỉ kiểm tra role đơn giản, mà còn phải kiểm tra dữ liệu động như:

taskId
authentication.name
taskService.isTaskOwner(...)

@Secured chỉ phù hợp với kiểm tra role cơ bản:

@Secured("ROLE_PO")

Còn @PreAuthorize mạnh hơn vì hỗ trợ SpEL, có thể gọi method trong service:

@PreAuthorize("@taskService.isTaskOwner(#taskId, authentication.name)")

Vì vậy trong bài này nên dùng @PreAuthorize.