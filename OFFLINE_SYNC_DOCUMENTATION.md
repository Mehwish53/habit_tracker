# Offline Support with Hive Sync

## Overview
The Habit Tracker now supports full offline functionality for tasks. When offline, users can add, edit, and delete tasks locally. All changes are stored in Hive database and automatically synced to the backend when connectivity is restored.

## Features

### 1. Local Storage (Hive)
- Tasks are stored locally in Hive database
- All task data including name, frequency, reminders, icons, categories persists locally
- Sync status tracked for each task

### 2. Automatic Sync
- Changes automatically sync when connection is restored
- Auto-retry mechanism for failed syncs
- Sync status indicators show pending/synced/failed states

### 3. Offline Operations
- **Add Tasks**: New tasks created offline are marked as "pending" and synced later
- **Edit Tasks**: Modifications offline are queued for sync
- **Delete Tasks**: Deletions marked for sync and processed when online
- **View Tasks**: All tasks (synced and pending) visible offline

### 4. Conflict Resolution
- Backend tasks automatically merged with local tasks
- Prevents duplicate tasks when syncing
- ID mapping ensures correct updates after first sync

### 5. Connectivity Monitoring
- Real-time connectivity status detection
- Offline indicator badge shown in UI when offline
- Automatic sync triggered on connection restoration

## Architecture

### LocalTaskService (`lib/services/local_task_service.dart`)
Core service handling all offline operations:

```
Methods:
- init()                    - Initialize Hive database
- addTask()                 - Save new task locally
- updateTask()              - Update existing task
- deleteTask()              - Mark task for deletion
- getAllTasks()             - Retrieve all local tasks
- getPendingSyncTasks()     - Get tasks needing sync
- syncAllTasks()            - Sync all pending changes
- mergeWithBackendTasks()   - Merge backend tasks with local
- startAutoSync()           - Listen for connectivity changes
```

### LocalTask Model (`lib/models/local_task.dart`)
Hive-compatible data model:

```
Fields:
- id              - Backend habit ID (null until synced)
- userId          - User ID
- name            - Task name
- category        - Task category
- frequency       - daily/weekly/monthly
- icon            - Task icon
- target          - Target count
- reminderTime    - HH:MM:SS format
- hasReminder     - Boolean reminder flag
- daysSelected    - Comma-separated days
- createdAt       - Timestamp
- isSynced        - Whether synced with backend
- syncStatus      - pending/synced/failed
- operationType   - create/update/delete
```

## Implementation Details

### TodayScreen Integration
```dart
// Checks connectivity on startup
Future<void> _checkConnectivity() async {
  final result = await Connectivity().checkConnectivity();
  setState(() {
    isOnline = result != ConnectivityResult.none;
  });
}

// Fetches from backend when online, local DB when offline
Future<void> fetchHabits() async {
  if (isOnline) {
    await _fetchFromBackend();
  } else {
    await _loadFromLocal();
  }
}
```

### AddHabitScreen Integration
```dart
// When online: Sync to backend
// When offline: Save to local DB marked as pending
await addHabit() {
  if (isOnline) {
    await _addHabitOnline(localTask, isEditing);
  } else {
    await localTaskService.addTask(localTask);
  }
}
```

### Sync Process
1. **User goes online** → Connectivity listener detects change
2. **Auto-sync triggered** → `syncAllTasks()` called
3. **For each pending task**:
   - CREATE: Post to backend, store returned ID
   - UPDATE: Update on backend with task ID
   - DELETE: Delete from backend, remove from local DB
4. **Update sync status** → Mark as 'synced' on success
5. **On failure** → Mark as 'failed', retry on next connection

## Database Structure

### Hive Box: `tasks`
Stores `LocalTask` objects with auto-incrementing keys:
```
[0] LocalTask(id: null, name: "Morning Jog", syncStatus: "pending", ...)
[1] LocalTask(id: 5, name: "Meditation", syncStatus: "synced", ...)
[2] LocalTask(id: null, name: "Read Book", syncStatus: "failed", ...)
```

### Hive Box: `sync_status`
Metadata for sync operations (future expansion)

## User Experience

### Offline Indicators
- Red banner at top of screen when offline
- "Offline" indicator visible to user
- Task sync status shown in UI (if implemented)

### Notifications
- Tasks created offline: "Saved offline. Will sync when online."
- Edit in offline mode: "Changes saved locally"
- Connection restored: "Syncing your tasks..." (in background)

## Error Handling

### Network Timeouts
- 15-second timeout for online operations
- Falls back to local save if backend unresponsive
- Queues for retry

### Sync Failures
- Individual task failures tracked
- Retry on next connectivity change
- User notified of persistent failures

### Data Integrity
- Hive atomicity ensures no partial writes
- Server response validation before local state change
- ID mapping prevents conflicts

## Limitations

### Current Scope
- Only tasks/habits support offline mode
- Community wall remains online-only
- Step tracking not yet offline-capable

### Future Enhancements
- Image attachments for tasks
- Task completion tracking offline
- Conflict resolution UI for sync conflicts
- Offline mode for community wall
- Local search across task history

## Testing Offline Mode

### Simulate Offline
1. Use Android Emulator: Ctrl+Shift+Z or CLI: `adb shell cmd connectivity airplane-mode enable`
2. Use iOS Simulator: Swipe up, disable WiFi and cellular
3. Or disconnect device network physically

### Test Workflow
1. Turn off network
2. Create task "Offline Task"
3. Turn network back on
4. Verify task appears in backend
5. Verify sync status updates

### Test Sync Failures
1. Create offline task
2. Disconnect network
3. Try manual sync (if implemented)
4. Verify "failed" status
5. Reconnect and verify retry

## Dependencies

Added to `pubspec.yaml`:
```yaml
hive: ^2.2.3
hive_flutter: ^1.1.0
connectivity_plus: ^5.0.0
```

## Performance Considerations

### Storage
- Hive is optimized for local storage
- Minimal overhead for small task counts
- Scales well to hundreds of tasks

### Sync Bandwidth
- Only pending changes synced
- Batch processing possible (future)
- Automatic cleanup of synced tasks

### Battery Impact
- Background connectivity listener minimal drain
- Foreground app monitors connectivity
- Sync on-demand (no polling)

## Debugging

### Enable Logging
```dart
// In local_task_service.dart
print('Syncing task: ${task.name}');
```

### Check Local DB
```dart
// Get all tasks
final tasks = localTaskService.getAllTasks();
print('Total tasks: ${tasks.length}');

// Get pending sync
final pending = localTaskService.getPendingSyncTasks();
print('Pending sync: ${pending.length}');
```

### View Sync Status
```dart
for (var task in tasks) {
  print('${task.name}: ${task.syncStatus}');
}
```
