# Graph Report - flutter_blackbox  (2026-12-02)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1758 nodes · 2293 edges · 97 communities (84 shown, 13 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 18 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `479387ef`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67
- Community 68
- Community 69
- Community 70
- Community 71
- Community 72
- Community 73
- Community 74
- Community 75
- Community 76
- Community 77
- Community 78
- Community 79
- Community 80
- Community 81
- Community 82
- Community 83
- Community 84
- Community 85
- Community 86
- Community 95
- Community 96

## God Nodes (most connected - your core abstractions)
1. `Win32Window` - 24 edges
2. `MessageHandler` - 12 edges
3. `FlutterWindow` - 10 edges
4. `Create` - 10 edges
5. `WndProc` - 10 edges
6. `MessageHandler` - 9 edges
7. `WindowClassRegistrar` - 7 edges
8. `_MyApplication` - 7 edges
9. `OnCreate` - 7 edges
10. `Destroy` - 7 edges

## Surprising Connections (you probably didn't know these)
- `DioBlackBoxAdapter` --inherits--> `BlackBoxHttpAdapter`  [EXTRACTED]
  bin/init.dart → lib/src/adapters/http/blackbox_http_adapter.dart
- `HttpBlackBoxAdapter` --inherits--> `BlackBoxHttpAdapter`  [EXTRACTED]
  bin/init.dart → lib/src/adapters/http/blackbox_http_adapter.dart
- `DioBlackBoxAdapter` --inherits--> `BlackBoxHttpAdapter`  [EXTRACTED]
  example/lib/blackbox_adapters.dart → lib/src/adapters/http/blackbox_http_adapter.dart
- `_TestHttpAdapter` --inherits--> `BlackBoxHttpAdapter`  [EXTRACTED]
  test/core/blackbox_setup_test.dart → lib/src/adapters/http/blackbox_http_adapter.dart
- `_ThrowingHttpAdapter` --inherits--> `BlackBoxHttpAdapter`  [EXTRACTED]
  test/core/blackbox_setup_test.dart → lib/src/adapters/http/blackbox_http_adapter.dart

## Import Cycles
- None detected.

## Communities (97 total, 13 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.02
Nodes (101): adapters/http/blackbox_http_adapter.dart, adapters/log/blackbox_log_adapter.dart, adapters/log/print_log_adapter.dart, adapters/observer/blackbox_observer.dart, adapters/socket/blackbox_socket_adapter.dart, BlackBoxThemeData get, BlackBoxTrigger get, core/crash/crash_store.dart (+93 more)

### Community 1 - "Community 1"
Cohesion: 0.02
Nodes (96): blackbox_trigger.dart, KeyEventCallback?, accentColor, _addStroke, _animController, annotationControls, build, _buildActionBtn (+88 more)

### Community 2 - "Community 2"
Cohesion: 0.05
Nodes (57): RegisterPlugins(), DartProject, HWND, LPARAM, LRESULT, UINT, WPARAM, FlutterWindow (+49 more)

### Community 3 - "Community 3"
Cohesion: 0.03
Nodes (62): adapter, adapterClass, addImport, allDeps, allLibs, attach, buffer, clear (+54 more)

### Community 4 - "Community 4"
Cohesion: 0.03
Nodes (58): ../../core/network/curl_exporter.dart, ../../core/network/har_exporter.dart, ../../core/network/network_replayer.dart, ../../core/network/network_throttle.dart, _applyFilters, build, _buildJsonTree, color (+50 more)

### Community 5 - "Community 5"
Cohesion: 0.04
Nodes (47): DateTime? get, FpsSnapshot get, _addRolling, _average, avgFrameMs, budgetMs, buildAvgMs, _buildDurations (+39 more)

### Community 6 - "Community 6"
Cohesion: 0.05
Nodes (31): Any, Cocoa, connectivity_plus, device_info_plus, AppDelegate, Bool, SceneDelegate, RunnerTests (+23 more)

### Community 7 - "Community 7"
Cohesion: 0.05
Nodes (41): adapters/storage/blackbox_storage_adapter.dart, _adapters, _AddKeyDialog, _AddKeyDialogState, _addNewKey, build, _clearAll, _controller (+33 more)

### Community 8 - "Community 8"
Cohesion: 0.05
Nodes (40): core/log/log_level.dart, build, _ClearButton, count, createState, current, dispose, entry (+32 more)

### Community 9 - "Community 9"
Cohesion: 0.05
Nodes (40): Client, ../core/capture/bounded_value.dart, broadcast, bytes, _checkConnection, _checkingConnectionGeneration, _client, _databaseUrl (+32 more)

### Community 10 - "Community 10"
Cohesion: 0.05
Nodes (39): FocusNode, build, _code, color, CompanionPanel, _CompanionPanelState, _connect, _connectionLostCallback (+31 more)

### Community 11 - "Community 11"
Cohesion: 0.05
Nodes (37): approximateBytes, _BoundedCapture, BoundedValue, bytes, capture, captureBoundedString, captureBoundedValue, _circularMarker (+29 more)

### Community 12 - "Community 12"
Cohesion: 0.06
Nodes (35): DateTime, CrashEntry, id, isFlutterError, library, message, stackTrace, timestamp (+27 more)

### Community 13 - "Community 13"
Cohesion: 0.06
Nodes (35): Color get, IconData get, incoming,, data, direction, eventName, id, outgoing (+27 more)

### Community 14 - "Community 14"
Cohesion: 0.05
Nodes (36): approximateRetainedBytes, _cachedEntries, capacity, _captureStringMap, clear, _completedController, completedStream, containsRequest (+28 more)

### Community 15 - "Community 15"
Cohesion: 0.06
Nodes (30): dart:math, decode, _decodeSync, estimateSize, JsonIsolate, _kThresholdBytes, prettyPrint, _prettyPrintSync (+22 more)

### Community 16 - "Community 16"
Cohesion: 0.06
Nodes (32): core/performance/fps_monitor.dart, core/performance/memory_info.dart, FpsSnapshot, budgetMs, build, capturing, color, createState (+24 more)

### Community 17 - "Community 17"
Cohesion: 0.06
Nodes (32): core/report/blackbox_report.dart, core/report/package_info_impl.dart, build, color, _copyMarkdown, _copyReport, createState, dispose (+24 more)

### Community 18 - "Community 18"
Cohesion: 0.06
Nodes (30): _activeStroke, AnnotationStroke, AnnotationTool, build, _calculateCentroid, _canvasRepaintNotifier, _centroid, color (+22 more)

### Community 19 - "Community 19"
Cohesion: 0.07
Nodes (29): src/adapters/http/blackbox_http_adapter.dart, src/adapters/log/blackbox_log_adapter.dart, src/adapters/log/print_log_adapter.dart, src/adapters/observer/blackbox_observer.dart, src/adapters/socket/blackbox_socket_adapter.dart, src/adapters/storage/blackbox_storage_adapter.dart, src/blackbox.dart, src/core/crash/crash_entry.dart (+21 more)

### Community 20 - "Community 20"
Cohesion: 0.11
Nodes (29): BlackBoxOverlay, _BlackBoxOverlayState, _BlackBoxPanel, _BlackBoxPanelState, _DraggableFloatingButton, _DraggableFloatingButtonState, _LazyIndexedStack, _LazyIndexedStackState (+21 more)

### Community 21 - "Community 21"
Cohesion: 0.09
Nodes (22): fl_register_plugins(), main(), first_frame_cb(), my_application_activate(), my_application_class_init(), my_application_dispose(), my_application_init(), my_application_local_command_line() (+14 more)

### Community 22 - "Community 22"
Cohesion: 0.07
Nodes (26): action, _addToHistory, approximateRetainedBytes, arguments, _cachedHistory, capacity, _captureArguments, _captureRouteName (+18 more)

### Community 23 - "Community 23"
Cohesion: 0.08
Nodes (26): _BlackBoxBadge, _PanelCard, _PanelHeader, _ResizablePanel, _ActionButton, _FilterChip, _JsonListTree, _JsonMapTree (+18 more)

### Community 24 - "Community 24"
Cohesion: 0.08
Nodes (24): build, color, _controller, copyText, createState, _debounceTimer, detail, dispose (+16 more)

### Community 25 - "Community 25"
Cohesion: 0.09
Nodes (23): core/journey/navigation_store.dart, NavigationEntry, _actionColor, _argsExpanded, build, createState, dispose, entry (+15 more)

### Community 26 - "Community 26"
Cohesion: 0.09
Nodes (22): _BlackBoxDioInterceptor?, Dio, DioBlackBoxAdapter, adapter, attach, clear, delete, detach (+14 more)

### Community 27 - "Community 27"
Cohesion: 0.09
Nodes (22): add, approximateRetainedBytes, _buffer, _cachedEntries, capacity, clear, _controller, dispose (+14 more)

### Community 28 - "Community 28"
Cohesion: 0.09
Nodes (21): Color, accentColor, backdropColor, badgeColor, borderColor, cardBackground, dark, data (+13 more)

### Community 29 - "Community 29"
Cohesion: 0.10
Nodes (20): critical,

  
  high,

  
  medium,, appInfo, BlackBoxReport, BugSeverity, bugTitle, crashes, deviceInfo, failedRequests (+12 more)

### Community 30 - "Community 30"
Cohesion: 0.10
Nodes (19): AnimationController, BlackBoxToast, build, createState, _ctrl, _current, _dismiss, dispose (+11 more)

### Community 31 - "Community 31"
Cohesion: 0.11
Nodes (19): build, color, count, _counts, createState, dispose, initState, label (+11 more)

### Community 32 - "Community 32"
Cohesion: 0.11
Nodes (18): Animation, _anim, build, controller, createState, _ctrl, dispose, emoji (+10 more)

### Community 33 - "Community 33"
Cohesion: 0.12
Nodes (17): blackbox_log_adapter.dart, core/log/log_entry.dart, dart:developer, DebugPrintCallback?, attach, BlackBoxLogAdapter, detach, emitLog (+9 more)

### Community 34 - "Community 34"
Cohesion: 0.11
Nodes (18): crash_entry.dart, add, approximateRetainedBytes, _cachedEntries, capacity, clear, _controller, CrashStore (+10 more)

### Community 35 - "Community 35"
Cohesion: 0.11
Nodes (18): Duration get, approximateRetainedBytes, _cachedCounts, capacity, _controller, _counts, dispose, _droppedEntryCount (+10 more)

### Community 36 - "Community 36"
Cohesion: 0.11
Nodes (18): approximateRetainedBytes, _cachedEvents, capacity, clear, _controller, dispose, _droppedEntryCount, _estimate (+10 more)

### Community 37 - "Community 37"
Cohesion: 0.11
Nodes (17): dart:ui, int?, androidSdkInt, connectivity, cpuArch, deviceInfo, deviceModel, fetchPlatformDeviceInfo (+9 more)

### Community 38 - "Community 38"
Cohesion: 0.11
Nodes (17): addRule, clearRules, id, _idCounter, intercept, isEnabled, matches, method (+9 more)

### Community 39 - "Community 39"
Cohesion: 0.11
Nodes (17): body, connectMs, dnsMs, downloadMs, durationMs, failureType, headers, isClientError (+9 more)

### Community 40 - "Community 40"
Cohesion: 0.11
Nodes (17): androidSdkInt, availableRamMb, batteryPercent, BlackBoxDeviceInfo, brightness, cpuArch, deviceModel, isCharging (+9 more)

### Community 41 - "Community 41"
Cohesion: 0.12
Nodes (16): ../capture/bounded_value.dart, companion/firebase_streamer.dart, journey_store.dart, BlackBoxNavigatorObserver, _broadcast, didPop, didPush, didRemove (+8 more)

### Community 42 - "Community 42"
Cohesion: 0.15
Nodes (16): ApiEvent, AppLaunchEvent, description, ErrorEvent, JourneyEvent, location, message, method (+8 more)

### Community 43 - "Community 43"
Cohesion: 0.12
Nodes (15): IconData, build, _buildDeviceReport, DevicePanel, icon, _InfoRow, label, _osVersion (+7 more)

### Community 44 - "Community 44"
Cohesion: 0.16
Nodes (15): BlackBoxTrigger, ctrl, floatingButton, FloatingButtonTrigger, hotkey, HotkeyTrigger, key, none (+7 more)

### Community 45 - "Community 45"
Cohesion: 0.13
Nodes (14): blackbox_adapters.dart, build, dio, HomeScreen, icon, main, MyApp, onTap (+6 more)

### Community 46 - "Community 46"
Cohesion: 0.14
Nodes (14): bool get, Duration, body, copyWith, delay, headers, _internal, isEnabled (+6 more)

### Community 47 - "Community 47"
Cohesion: 0.15
Nodes (9): package:flutter_blackbox/src/core/journey/navigation_store.dart, package:flutter_blackbox/src/core/network/network_redactor.dart, package:flutter_blackbox/src/core/performance/fps_monitor.dart, package:flutter_blackbox/src/core/rebuild/rebuild_store.dart, package:flutter_test/flutter_test.dart, main, main, main (+1 more)

### Community 48 - "Community 48"
Cohesion: 0.17
Nodes (11): dart:collection, int get, approximateRetainedBytes, capacity, _captureEvent, clear, _droppedEntryCount, _events (+3 more)

### Community 49 - "Community 49"
Cohesion: 0.24
Nodes (9): wWinMain(), string, wchar_t, CreateAndAttachConsole(), GetCommandLineArguments(), Utf8FromUtf16(), _In_, _In_opt_ (+1 more)

### Community 50 - "Community 50"
Cohesion: 0.18
Nodes (9): dart:convert, CurlExporter, _escapeShell, toCurl, ../network/network_request.dart, package:flutter_blackbox/src/core/capture/bounded_value.dart, _BadString, main (+1 more)

### Community 51 - "Community 51"
Cohesion: 0.18
Nodes (10): background_color, description, display, icons, name, orientation, prefer_related_applications, short_name (+2 more)

### Community 52 - "Community 52"
Cohesion: 0.20
Nodes (8): ../blackbox.dart, dart:io, NetworkReplayerImpl, replay, _replayCounter, getCurrentRss, getMaxRss, static int

### Community 53 - "Community 53"
Cohesion: 0.20
Nodes (9): core/network/mock_response.dart, ../../core/network/network_request.dart, core/network/network_response.dart, attach, detach, intercept, name, onRequest (+1 more)

### Community 54 - "Community 54"
Cohesion: 0.20
Nodes (9): clear, defaultSensitivePatterns, delete, isSensitiveKey, name, readAll, sensitiveKeyPatterns, write (+1 more)

### Community 55 - "Community 55"
Cohesion: 0.22
Nodes (8): SocketIOBlackBoxAdapter, core/socket/socket_event.dart, attach, BlackBoxSocketAdapter, detach, name, onEvent, MockSocketAdapter

### Community 56 - "Community 56"
Cohesion: 0.25
Nodes (7): NetworkReplayer, replay, NetworkReplayerImpl, replay, network_replayer_stub.dart, network_request.dart, network_response.dart

### Community 57 - "Community 57"
Cohesion: 0.22
Nodes (8): attach, clear, delete, detach, main, name, readAll, write

### Community 58 - "Community 58"
Cohesion: 0.29
Nodes (6): core/crash/crash_entry.dart, core/network/network_store.dart, onCrash, onLog, onNetworkError, onNetworkResponse

### Community 59 - "Community 59"
Cohesion: 0.29
Nodes (6): dart:async, GestureBinding, journey_event.dart, BlackBoxGestureObserver, handleEvent, package:flutter/gestures.dart

### Community 60 - "Community 60"
Cohesion: 0.29
Nodes (6): emoji, error, label, LogLevel, String get, verbose,

  
  debug,

  
  info,

  
  warning,

### Community 61 - "Community 61"
Cohesion: 0.29
Nodes (6): _buildEntry, HarExporter, _safeJsonEncode, _statusText, toHar, network_store.dart

### Community 62 - "Community 62"
Cohesion: 0.29
Nodes (6): delayMs, enabled, instance, intercept, NetworkThrottle, static final

### Community 63 - "Community 63"
Cohesion: 0.29
Nodes (6): package:flutter_blackbox/src/core/network/curl_exporter.dart, package:flutter_blackbox/src/core/network/har_exporter.dart, package:flutter_blackbox/src/core/network/network_request.dart, package:flutter_blackbox/src/core/network/network_response.dart, package:flutter_blackbox/src/core/network/network_store.dart, main

### Community 64 - "Community 64"
Cohesion: 0.29
Nodes (5): package:flutter_blackbox/src/overlay/panels/companion_panel.dart, package:flutter_blackbox/src/overlay/panels/qa/qa_annotation_layer.dart, package:flutter/material.dart, main, main

### Community 65 - "Community 65"
Cohesion: 0.33
Nodes (6): DioBlackBoxAdapter, HttpBlackBoxAdapter, DioBlackBoxAdapter, BlackBoxHttpAdapter, _TestHttpAdapter, _ThrowingHttpAdapter

### Community 66 - "Community 66"
Cohesion: 0.33
Nodes (4): main, package:blackbox_example/main.dart, package:flutter_blackbox/flutter_blackbox.dart, main

### Community 67 - "Community 67"
Cohesion: 0.33
Nodes (5): package:flutter_blackbox/src/companion/firebase_streamer.dart, package:http/http.dart, package:http/testing.dart, Response, main

### Community 68 - "Community 68"
Cohesion: 0.40
Nodes (4): package:flutter_blackbox/src/core/log/log_entry.dart, package:flutter_blackbox/src/core/log/log_level.dart, package:flutter_blackbox/src/core/log/log_store.dart, main

### Community 69 - "Community 69"
Cohesion: 0.50
Nodes (4): SharedPrefsStorageAdapter, SharedPrefsStorageAdapter, BlackBoxStorageAdapter, MockStorageAdapter

### Community 70 - "Community 70"
Cohesion: 0.50
Nodes (4): CustomPainter, _FpsGaugePainter, _FpsGraphPainter, _AnnotationPainter

### Community 71 - "Community 71"
Cohesion: 0.50
Nodes (3): package:flutter_blackbox/src/core/journey/journey_event.dart, package:flutter_blackbox/src/core/journey/journey_store.dart, main

### Community 72 - "Community 72"
Cohesion: 0.50
Nodes (3): package:flutter_blackbox/src/core/network/mock_engine.dart, package:flutter_blackbox/src/core/network/mock_response.dart, main

### Community 73 - "Community 73"
Cohesion: 0.67
Nodes (3): _BlackBoxDioInterceptor, _BlackBoxDioInterceptor, Interceptor

### Community 76 - "Community 76"
Cohesion: 0.67
Nodes (3): _RefreshableValueNotifier, T, ValueNotifier

### Community 79 - "Community 79"
Cohesion: 0.67
Nodes (3): _ConnectionCodeDialog, _ConnectionCodeDialogState, TickerProviderStateMixin

## Knowledge Gaps
- **1123 isolated node(s):** `_appInfo`, `_autoRebuildTracking`, `BlackBox`, `broadcastDeviceInfo`, `buildReport` (+1118 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **13 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `BlackBoxThemeData` connect `Community 43` to `Community 0`, `Community 1`, `Community 10`, `Community 28`?**
  _High betweenness centrality (0.010) - this node is a cross-community bridge._
- **Why does `_ConnectionCodeDialogState` connect `Community 79` to `Community 10`, `Community 20`?**
  _High betweenness centrality (0.010) - this node is a cross-community bridge._
- **Why does `JourneyEvent` connect `Community 42` to `Community 48`?**
  _High betweenness centrality (0.005) - this node is a cross-community bridge._
- **What connects `_appInfo`, `_autoRebuildTracking`, `BlackBox` to the rest of the system?**
  _1123 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.0196078431372549 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.020618556701030927 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.05311676909569798 - nodes in this community are weakly interconnected._