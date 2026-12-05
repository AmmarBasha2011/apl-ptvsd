# مكتبة ptvsd للغة APL

مكتبة ptvsd للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `ptvsd`.

## التثبيت

```
عمار مكتبة تحميل ptvsd
```

أو من داخل مشروعك:

```apl
استورد ptvsd
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `ptvsd`، فلازم تكون متسطبة:

```
pip install ptvsd
```

## الكلمات اللي بتضيفها

**228 عنصراً عربياً** (الدوال: 208، الثوابت: 20).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بتفسد_اتاتش_سكريبت_بتفسد_بيد_اتاتش` | `ptvsd.attach_script_ptvsd_pid.attach` | دالة |
| `بتفسد_اتاتش_سيرفير_اتاتش` | `ptvsd.attach_server.attach` | دالة |
| `بتفسد_اتاتش_سيرفير_انتظار_فور_اتاتش` | `ptvsd.attach_server.wait_for_attach` | دالة |
| `بتفسد_اتاتش_سيرفير_بريك_ينتو_ديبوجير` | `ptvsd.attach_server.break_into_debugger` | دالة |
| `بتفسد_اتاتش_سيرفير_ديبوج_ثيس_ثريد` | `ptvsd.attach_server.debug_this_thread` | دالة |
| `بتفسد_اتاتش_سيرفير_هل_اتاتشيد` | `ptvsd.attach_server.is_attached` | دالة |
| `بتفسد_اتاتش_سيرفير_ينابل_اتاتش` | `ptvsd.attach_server.enable_attach` | دالة |
| `بتفسد_بيديفد_هوكس_ينستال` | `ptvsd.pydevd_hooks.install` | دالة |
| `بتفسد_دايمون_دايمون` | `ptvsd.daemon.Daemon` | دالة |
| `بتفسد_دايمون_دايمون_أساس` | `ptvsd.daemon.DaemonBase` | دالة |
| `بتفسد_دايمون_دايمون_أساس_أغلق` | `ptvsd.daemon.DaemonBase.close` | دالة |
| `بتفسد_دايمون_دايمون_أساس_بدء` | `ptvsd.daemon.DaemonBase.start` | دالة |
| `بتفسد_دايمون_دايمون_أساس_بدء_سيرفير` | `ptvsd.daemon.DaemonBase.start_server` | دالة |
| `بتفسد_دايمون_دايمون_أساس_بدء_سيسيون` | `ptvsd.daemon.DaemonBase.start_session` | دالة |
| `بتفسد_دايمون_دايمون_أساس_بدء_كلينت` | `ptvsd.daemon.DaemonBase.start_client` | دالة |
| `بتفسد_دايمون_دايمون_أساس_رونينج` | `ptvsd.daemon.DaemonBase.running` | دالة |
| `بتفسد_دايمون_دايمون_أساس_ستارتيد` | `ptvsd.daemon.DaemonBase.started` | دالة |
| `بتفسد_دايمون_دايمون_أساس_هل_رونينج` | `ptvsd.daemon.DaemonBase.is_running` | دالة |
| `بتفسد_دايمون_دايمون_خطأ` | `ptvsd.daemon.DaemonError` | دالة |
| `بتفسد_دايمون_دايمون_ستوبيد_خطأ` | `ptvsd.daemon.DaemonStoppedError` | دالة |
| `بتفسد_دايمون_دايمون_كلوسيد_خطأ` | `ptvsd.daemon.DaemonClosedError` | دالة |
| `بتفسد_ديبوجير_ديبوج` | `ptvsd.debugger.debug` | دالة |
| `بتفسد_رونير_دايمون` | `ptvsd.runner.Daemon` | دالة |
| `بتفسد_رونير_دايمون_انتظار_فور_لاونتش` | `ptvsd.runner.Daemon.wait_for_launch` | دالة |
| `بتفسد_رونير_شغّل` | `ptvsd.runner.run` | دالة |
| `بتفسد_رونير_نو_سوكيت` | `ptvsd.runner.NoSocket` | دالة |
| `بتفسد_رونير_نو_سوكيت_أغلق` | `ptvsd.runner.NoSocket.close` | دالة |
| `بتفسد_رونير_نو_سوكيت_شوتدون` | `ptvsd.runner.NoSocket.shutdown` | دالة |
| `بتفسد_ريريس_3_ريريس` | `ptvsd.reraise3.reraise` | دالة |
| `بتفسد_سجل_إلى_ملف` | `ptvsd.log.to_file` | دالة |
| `بتفسد_سجل_استثناء` | `ptvsd.log.exception` | دالة |
| `بتفسد_سجل_اكتب` | `ptvsd.log.write` | دالة |
| `بتفسد_سجل_تيميستامب` | `ptvsd.log.timestamp` | دالة |
| `بتفسد_سجل_ستاك` | `ptvsd.log.stack` | دالة |
| `بتفسد_سجل_سوسبيند_هاندلينج` | `ptvsd.log.suspend_handling` | دالة |
| `بتفسد_سجل_فورماتير` | `ptvsd.log.Formatter` | دالة |
| `بتفسد_سجل_فورماتير_كونفيرت_فيلد` | `ptvsd.log.Formatter.convert_field` | دالة |
| `بتفسد_سجل_كورينت_هاندلير` | `ptvsd.log.current_handler` | دالة |
| `بتفسد_سجل_هاندلينج` | `ptvsd.log.handling` | دالة |
| `بتفسد_سجل_هل_ينابليد` | `ptvsd.log.is_enabled` | دالة |
| `بتفسد_سجل_يسكابيد_يكسيبتيونس` | `ptvsd.log.escaped_exceptions` | دالة |
| `بتفسد_سوكيت_أغلق_سوكيت` | `ptvsd.socket.close_socket` | دالة |
| `بتفسد_سوكيت_إنشاء_سيرفير` | `ptvsd.socket.create_server` | دالة |
| `بتفسد_سوكيت_إنشاء_كلينت` | `ptvsd.socket.create_client` | دالة |
| `بتفسد_سوكيت_ادريس` | `ptvsd.socket.Address` | دالة |
| `بتفسد_سوكيت_ادريس_اس_سيرفير` | `ptvsd.socket.Address.as_server` | دالة |
| `بتفسد_سوكيت_ادريس_اس_كلينت` | `ptvsd.socket.Address.as_client` | دالة |
| `بتفسد_سوكيت_ادريس_فروم_راو` | `ptvsd.socket.Address.from_raw` | دالة |
| `بتفسد_سوكيت_شوت_دون` | `ptvsd.socket.shut_down` | دالة |
| `بتفسد_سوكيت_كونفيرت_يوف` | `ptvsd.socket.convert_eof` | دالة |
| `بتفسد_سوكيت_كونيكت` | `ptvsd.socket.connect` | دالة |
| `بتفسد_سوكيت_كيب_اليف` | `ptvsd.socket.KeepAlive` | دالة |
| `بتفسد_سوكيت_كيب_اليف_ابلي` | `ptvsd.socket.KeepAlive.apply` | دالة |
| `بتفسد_سوكيت_كيب_اليف_فروم_راو` | `ptvsd.socket.KeepAlive.from_raw` | دالة |
| `بتفسد_سوكيت_مهلة_خطأ` | `ptvsd.socket.TimeoutError` | دالة |
| `بتفسد_سوكيت_هل_سوكيت` | `ptvsd.socket.is_socket` | دالة |
| `بتفسد_سوكيت_يجنوريد_يرنو` | `ptvsd.socket.ignored_errno` | دالة |
| `بتفسد_سيسيون_بي_ديفد_ديبوج_سيسيون` | `ptvsd.session.PyDevdDebugSession` | دالة |
| `بتفسد_سيسيون_بي_ديفد_ديبوج_سيسيون_هاندل_بيديفد_ميساج` | `ptvsd.session.PyDevdDebugSession.handle_pydevd_message` | دالة |
| `بتفسد_سيسيون_ديبوج_سيسيون` | `ptvsd.session.DebugSession` | دالة |
| `بتفسد_سيسيون_ديبوج_سيسيون_انتظار_ونتيل_ستوبيد` | `ptvsd.session.DebugSession.wait_until_stopped` | دالة |
| `بتفسد_سيسيون_ديبوج_سيسيون_فروم_راو` | `ptvsd.session.DebugSession.from_raw` | دالة |
| `بتفسد_سيسيون_ديبوج_سيسيون_فروم_سيرفير_سوكيت` | `ptvsd.session.DebugSession.from_server_socket` | دالة |
| `بتفسد_سيسيون_ديبوج_سيسيون_هاندل_ديبوجير_ستوبيد` | `ptvsd.session.DebugSession.handle_debugger_stopped` | دالة |
| `بتفسد_سيسيون_ديبوج_سيسيون_هاندل_يكسيتينج` | `ptvsd.session.DebugSession.handle_exiting` | دالة |
| `بتفسد_غلاف_NOOP` | `ptvsd.wrapper.NOOP` | دالة |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور` | `ptvsd.wrapper.VSCLifecycleMsgProcessor` | دالة |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور_عند_اتاتش` | `ptvsd.wrapper.VSCLifecycleMsgProcessor.on_attach` | دالة |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور_عند_ديسكونيكت` | `ptvsd.wrapper.VSCLifecycleMsgProcessor.on_disconnect` | دالة |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور_عند_لاونتش` | `ptvsd.wrapper.VSCLifecycleMsgProcessor.on_launch` | دالة |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور_عند_ينيتياليز` | `ptvsd.wrapper.VSCLifecycleMsgProcessor.on_initialize` | دالة |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور_هاندل_ديبوجير_ستوبيد` | `ptvsd.wrapper.VSCLifecycleMsgProcessor.handle_debugger_stopped` | دالة |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور_هاندل_يكسيتينج` | `ptvsd.wrapper.VSCLifecycleMsgProcessor.handle_exiting` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور` | `ptvsd.wrapper.VSCodeMessageProcessor` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_أساس` | `ptvsd.wrapper.VSCodeMessageProcessorBase` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_أساس_أغلق` | `ptvsd.wrapper.VSCodeMessageProcessorBase.close` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_أساس_انتظار_وهيل_كونيكتيد` | `ptvsd.wrapper.VSCodeMessageProcessorBase.wait_while_connected` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_أساس_انتظار_وهيل_ليستينينج` | `ptvsd.wrapper.VSCodeMessageProcessorBase.wait_while_listening` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_أساس_بدء` | `ptvsd.wrapper.VSCodeMessageProcessorBase.start` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_أساس_سيند_خطأ_ريسبونس` | `ptvsd.wrapper.VSCodeMessageProcessorBase.send_error_response` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_أغلق` | `ptvsd.wrapper.VSCodeMessageProcessor.close` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_اسينك_ميثود` | `ptvsd.wrapper.VSCodeMessageProcessor.async_method` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_اسينك_هاندلير` | `ptvsd.wrapper.VSCodeMessageProcessor.async_handler` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_بدء` | `ptvsd.wrapper.VSCodeMessageProcessor.start` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_بدء_سوبروسيس_نوتيفير` | `ptvsd.wrapper.VSCodeMessageProcessor.start_subprocess_notifier` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_بيديفد_ريكويست` | `ptvsd.wrapper.VSCodeMessageProcessor.pydevd_request` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_بيديفد_نوتيفي` | `ptvsd.wrapper.VSCodeMessageProcessor.pydevd_notify` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_استثناء_معلومات` | `ptvsd.wrapper.VSCodeMessageProcessor.on_exceptionInfo` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_التالي` | `ptvsd.wrapper.VSCodeMessageProcessor.on_next` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_باوس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pause` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بتفسد_سيستيم_معلومات` | `ptvsd.wrapper.VSCodeMessageProcessor.on_ptvsd_systemInfo` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_بروسيس_يفينت` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_process_event` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_ثريد_إنشاء` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_thread_create` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_ثريد_ريسوم_سينجل_نوتيفيكاتيون` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_thread_resume_single_notification` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_ثريد_سوسبيند_سينجل_نوتيفيكاتيون` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_thread_suspend_single_notification` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_ثريد_كيل` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_thread_kill` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_كمد_اكتب_إلى_كونسول_2` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_cmd_write_to_console2` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_مودول_يفينت` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_module_event` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_يفينت` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_event` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_بيديفد_ينبوت_ريكويستيد` | `ptvsd.wrapper.VSCodeMessageProcessor.on_pydevd_input_requested` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ثريدس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_threads` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_جوتو` | `ptvsd.wrapper.VSCodeMessageProcessor.on_goto` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_جوتو_تارجيتس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_gotoTargets` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ساورك` | `ptvsd.wrapper.VSCodeMessageProcessor.on_source` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ستاك_تراك` | `ptvsd.wrapper.VSCodeMessageProcessor.on_stackTrace` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ستيب_اوت` | `ptvsd.wrapper.VSCodeMessageProcessor.on_stepOut` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ستيب_ين` | `ptvsd.wrapper.VSCodeMessageProcessor.on_stepIn` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_سكوبيس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_scopes` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ضبط_استثناء_بريكبوينتس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_setExceptionBreakpoints` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ضبط_بريكبوينتس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_setBreakpoints` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ضبط_بيديفد_ساورك_طبّق` | `ptvsd.wrapper.VSCodeMessageProcessor.on_setPydevdSourceMap` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ضبط_ديبوجير_بروبيرتي` | `ptvsd.wrapper.VSCodeMessageProcessor.on_setDebuggerProperty` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ضبط_فاريابل` | `ptvsd.wrapper.VSCodeMessageProcessor.on_setVariable` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_ضبط_يكسبريسيون` | `ptvsd.wrapper.VSCodeMessageProcessor.on_setExpression` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_فاريابليس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_variables` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_كومبليتيونس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_completions` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_كونتينوي` | `ptvsd.wrapper.VSCodeMessageProcessor.on_continue` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_كونفيجوراتيون_دون` | `ptvsd.wrapper.VSCodeMessageProcessor.on_configurationDone` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_مودوليس` | `ptvsd.wrapper.VSCodeMessageProcessor.on_modules` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_عند_يفالوات` | `ptvsd.wrapper.VSCodeMessageProcessor.on_evaluate` | دالة |
| `بتفسد_غلاف_VS_كود_ميساج_بروسيسور_نوم` | `ptvsd.wrapper.VSCodeMessageProcessor.sleep` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت` | `ptvsd.wrapper.PydevdSocket` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_أغلق` | `ptvsd.wrapper.PydevdSocket.close` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_بيديفد_ريكويست` | `ptvsd.wrapper.PydevdSocket.pydevd_request` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_بيديفد_نوتيفي` | `ptvsd.wrapper.PydevdSocket.pydevd_notify` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_جيتبيرنام` | `ptvsd.wrapper.PydevdSocket.getpeername` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_جيتسوكنام` | `ptvsd.wrapper.PydevdSocket.getsockname` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_ريكف` | `ptvsd.wrapper.PydevdSocket.recv` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_ريكف_ينتو` | `ptvsd.wrapper.PydevdSocket.recv_into` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_سيند` | `ptvsd.wrapper.PydevdSocket.send` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_سيندال` | `ptvsd.wrapper.PydevdSocket.sendall` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_شوتدون` | `ptvsd.wrapper.PydevdSocket.shutdown` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_ماك_باكيت` | `ptvsd.wrapper.PydevdSocket.make_packet` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_ماك_جسون_باكيت` | `ptvsd.wrapper.PydevdSocket.make_json_packet` | دالة |
| `بتفسد_غلاف_بيديفد_سوكيت_ماكيفيل` | `ptvsd.wrapper.PydevdSocket.makefile` | دالة |
| `بتفسد_غلاف_مسار_إلى_ونيكود` | `ptvsd.wrapper.path_to_unicode` | دالة |
| `بتفسد_غلاف_منطقي_بارسير` | `ptvsd.wrapper.bool_parser` | دالة |
| `بتفسد_غلاف_ونسوبورتيد_بي_ديفد_كوماند_خطأ` | `ptvsd.wrapper.UnsupportedPyDevdCommandError` | دالة |
| `بتفسد_غلاف_ونكوت` | `ptvsd.wrapper.unquote` | دالة |
| `بتفسد_فوتوريس_فوتور` | `ptvsd.futures.Future` | دالة |
| `بتفسد_فوتوريس_فوتور_أضف_دون_رد_نداء` | `ptvsd.futures.Future.add_done_callback` | دالة |
| `بتفسد_فوتوريس_فوتور_احذف_دون_رد_نداء` | `ptvsd.futures.Future.remove_done_callback` | دالة |
| `بتفسد_فوتوريس_فوتور_ضبط_نتيجة` | `ptvsd.futures.Future.set_result` | دالة |
| `بتفسد_فوتوريس_فوتور_ضبط_يكسك_معلومات` | `ptvsd.futures.Future.set_exc_info` | دالة |
| `بتفسد_فوتوريس_فوتور_نتيجة` | `ptvsd.futures.Future.result` | دالة |
| `بتفسد_فوتوريس_فوتور_يكسك_معلومات` | `ptvsd.futures.Future.exc_info` | دالة |
| `بتفسد_فوتوريس_نتيجة` | `ptvsd.futures.Result` | دالة |
| `بتفسد_فوتوريس_وراب_اسينك` | `ptvsd.futures.wrap_async` | دالة |
| `بتفسد_فوتوريس_يفينت_لوب` | `ptvsd.futures.EventLoop` | دالة |
| `بتفسد_فوتوريس_يفينت_لوب_إنشاء_فوتور` | `ptvsd.futures.EventLoop.create_future` | دالة |
| `بتفسد_فوتوريس_يفينت_لوب_إيقاف` | `ptvsd.futures.EventLoop.stop` | دالة |
| `بتفسد_فوتوريس_يفينت_لوب_استدعاء_سون` | `ptvsd.futures.EventLoop.call_soon` | دالة |
| `بتفسد_فوتوريس_يفينت_لوب_استدعاء_سون_ثريدساف` | `ptvsd.futures.EventLoop.call_soon_threadsafe` | دالة |
| `بتفسد_فوتوريس_يفينت_لوب_شغّل_فوريفير` | `ptvsd.futures.EventLoop.run_forever` | دالة |
| `بتفسد_مولتيبروك_إيقاف_ليستينينج_فور_سوبروسيسيس` | `ptvsd.multiproc.stop_listening_for_subprocesses` | دالة |
| `بتفسد_مولتيبروك_باتش_ارجس` | `ptvsd.multiproc.patch_args` | دالة |
| `بتفسد_مولتيبروك_باتش_اند_كوت_ارجس` | `ptvsd.multiproc.patch_and_quote_args` | دالة |
| `بتفسد_مولتيبروك_سوبروسيس_ليستينير_بورت` | `ptvsd.multiproc.subprocess_listener_port` | دالة |
| `بتفسد_مولتيبروك_كيل_سوبروسيسيس` | `ptvsd.multiproc.kill_subprocesses` | دالة |
| `بتفسد_مولتيبروك_ليستين_فور_سوبروسيسيس` | `ptvsd.multiproc.listen_for_subprocesses` | دالة |
| `بتفسد_مولتيبروك_نوتيفي_روت` | `ptvsd.multiproc.notify_root` | دالة |
| `بتفسد_ميساجينج_اوتجوينج_ريكويست` | `ptvsd.messaging.OutgoingRequest` | دالة |
| `بتفسد_ميساجينج_اوتجوينج_ريكويست_انتظار_فور_ريسبونس` | `ptvsd.messaging.OutgoingRequest.wait_for_response` | دالة |
| `بتفسد_ميساجينج_اوتجوينج_ريكويست_عند_ريسبونس` | `ptvsd.messaging.OutgoingRequest.on_response` | دالة |
| `بتفسد_ميساجينج_جسون_IO_تدفق` | `ptvsd.messaging.JsonIOStream` | دالة |
| `بتفسد_ميساجينج_جسون_IO_تدفق_أغلق` | `ptvsd.messaging.JsonIOStream.close` | دالة |
| `بتفسد_ميساجينج_جسون_IO_تدفق_اقرأ_جسون` | `ptvsd.messaging.JsonIOStream.read_json` | دالة |
| `بتفسد_ميساجينج_جسون_IO_تدفق_اكتب_جسون` | `ptvsd.messaging.JsonIOStream.write_json` | دالة |
| `بتفسد_ميساجينج_جسون_IO_تدفق_فروم_ستديو` | `ptvsd.messaging.JsonIOStream.from_stdio` | دالة |
| `بتفسد_ميساجينج_جسون_IO_تدفق_فروم_سوكيت` | `ptvsd.messaging.JsonIOStream.from_socket` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل` | `ptvsd.messaging.JsonMessageChannel` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_أغلق` | `ptvsd.messaging.JsonMessageChannel.close` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_انتظار` | `ptvsd.messaging.JsonMessageChannel.wait` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_بدء` | `ptvsd.messaging.JsonMessageChannel.start` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_سيند_ريكويست` | `ptvsd.messaging.JsonMessageChannel.send_request` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_سيند_يفينت` | `ptvsd.messaging.JsonMessageChannel.send_event` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_عند_ديسكونيكت` | `ptvsd.messaging.JsonMessageChannel.on_disconnect` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_عند_ريسبونس` | `ptvsd.messaging.JsonMessageChannel.on_response` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_عند_ريكويست` | `ptvsd.messaging.JsonMessageChannel.on_request` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_عند_ميساج` | `ptvsd.messaging.JsonMessageChannel.on_message` | دالة |
| `بتفسد_ميساجينج_جسون_ميساج_تشانيل_عند_يفينت` | `ptvsd.messaging.JsonMessageChannel.on_event` | دالة |
| `بتفسد_ميساجينج_ريسبونس` | `ptvsd.messaging.Response` | دالة |
| `بتفسد_ميساجينج_ريكويست` | `ptvsd.messaging.Request` | دالة |
| `بتفسد_ميساجينج_ريكويست_فيلور` | `ptvsd.messaging.RequestFailure` | دالة |
| `بتفسد_ميساجينج_ميساج_هاندليرس` | `ptvsd.messaging.MessageHandlers` | دالة |
| `بتفسد_ميساجينج_يفينت` | `ptvsd.messaging.Event` | دالة |
| `بتفسد_يبكجسون_إلى_بايتات` | `ptvsd.ipcjson.to_bytes` | دالة |
| `بتفسد_يبكجسون_سوكيت_IO` | `ptvsd.ipcjson.SocketIO` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل` | `ptvsd.ipcjson.IpcChannel` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_أغلق` | `ptvsd.ipcjson.IpcChannel.close` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_بروسيس_ميساجيس` | `ptvsd.ipcjson.IpcChannel.process_messages` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_بروسيس_واحد_ميساج` | `ptvsd.ipcjson.IpcChannel.process_one_message` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_سيند_ريسبونس` | `ptvsd.ipcjson.IpcChannel.send_response` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_سيند_يفينت` | `ptvsd.ipcjson.IpcChannel.send_event` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_ضبط_يكسيت` | `ptvsd.ipcjson.IpcChannel.set_exit` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_عند_ريسبونس` | `ptvsd.ipcjson.IpcChannel.on_response` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_عند_ريكويست` | `ptvsd.ipcjson.IpcChannel.on_request` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_عند_يفينت` | `ptvsd.ipcjson.IpcChannel.on_event` | دالة |
| `بتفسد_يبكجسون_يبك_تشانيل_عند_ينفاليد_ريكويست` | `ptvsd.ipcjson.IpcChannel.on_invalid_request` | دالة |
| `بتفسد_يبكجسون_ينفاليد_كونتينت_خطأ` | `ptvsd.ipcjson.InvalidContentError` | دالة |
| `بتفسد_يبكجسون_ينفاليد_هيدير_خطأ` | `ptvsd.ipcjson.InvalidHeaderError` | دالة |
| `بتفسد_يكسيت_هاندليرس_الريدي_ينستاليد_خطأ` | `ptvsd.exit_handlers.AlreadyInstalledError` | دالة |
| `بتفسد_يكسيت_هاندليرس_كيل_كورينت_بروك` | `ptvsd.exit_handlers.kill_current_proc` | دالة |
| `بتفسد_يكسيت_هاندليرس_ونسوبورتيد_سيجنال_خطأ` | `ptvsd.exit_handlers.UnsupportedSignalError` | دالة |
| `بتفسد_يكسيت_هاندليرس_يكسيت_هاندليرس` | `ptvsd.exit_handlers.ExitHandlers` | دالة |
| `بتفسد_يكسيت_هاندليرس_يكسيت_هاندليرس_أضف_اتيكسيت_هاندلير` | `ptvsd.exit_handlers.ExitHandlers.add_atexit_handler` | دالة |
| `بتفسد_يكسيت_هاندليرس_يكسيت_هاندليرس_أضف_سيجنال_هاندلير` | `ptvsd.exit_handlers.ExitHandlers.add_signal_handler` | دالة |
| `بتفسد_يكسيت_هاندليرس_يكسيت_هاندليرس_ينستال` | `ptvsd.exit_handlers.ExitHandlers.install` | دالة |
| `بتفسد_اتاتش_سيرفير_WAIT_مهلة` | `ptvsd.attach_server.WAIT_TIMEOUT` | ثابت |
| `بتفسد_اتاتش_سيرفير_افتراضي_HOST` | `ptvsd.attach_server.DEFAULT_HOST` | ثابت |
| `بتفسد_اتاتش_سيرفير_افتراضي_PORT` | `ptvsd.attach_server.DEFAULT_PORT` | ثابت |
| `بتفسد_دايمون_دايمون_خطأ_MSG` | `ptvsd.daemon.DaemonError.MSG` | ثابت |
| `بتفسد_دايمون_دايمون_ستوبيد_خطأ_MSG` | `ptvsd.daemon.DaemonStoppedError.MSG` | ثابت |
| `بتفسد_دايمون_دايمون_كلوسيد_خطأ_MSG` | `ptvsd.daemon.DaemonClosedError.MSG` | ثابت |
| `بتفسد_رونير_دايمون_لاونتش_مهلة` | `ptvsd.runner.Daemon.LAUNCH_TIMEOUT` | ثابت |
| `بتفسد_رونير_هوستنام` | `ptvsd.runner.HOSTNAME` | ثابت |
| `بتفسد_سوكيت_كيب_اليف_IDLE` | `ptvsd.socket.KeepAlive.IDLE` | ثابت |
| `بتفسد_سوكيت_كيب_اليف_MAX_FAILS` | `ptvsd.socket.KeepAlive.MAX_FAILS` | ثابت |
| `بتفسد_سوكيت_كيب_اليف_ينتيرفال` | `ptvsd.socket.KeepAlive.INTERVAL` | ثابت |
| `بتفسد_سيسيون_ديبوج_سيسيون_FAIL_ON_الريدي_ستوبيد` | `ptvsd.session.DebugSession.FAIL_ON_ALREADY_STOPPED` | ثابت |
| `بتفسد_سيسيون_ديبوج_سيسيون_FAIL_ON_الريدي_كلوسيد` | `ptvsd.session.DebugSession.FAIL_ON_ALREADY_CLOSED` | ثابت |
| `بتفسد_سيسيون_ديبوج_سيسيون_NAME` | `ptvsd.session.DebugSession.NAME` | ثابت |
| `بتفسد_غلاف_NORM_PTVSD_DIR_PATH` | `ptvsd.wrapper.NORM_PTVSD_DIR_PATH` | ثابت |
| `بتفسد_غلاف_PTVSD_DIR_PATH` | `ptvsd.wrapper.PTVSD_DIR_PATH` | ثابت |
| `بتفسد_غلاف_PYDEV_FILE` | `ptvsd.wrapper.PYDEV_FILE` | ثابت |
| `بتفسد_غلاف_VSC_ليفيسيكل_مسج_بروسيسور_يكسيتويت` | `ptvsd.wrapper.VSCLifecycleMsgProcessor.EXITWAIT` | ثابت |
| `بتفسد_غلاف_WAIT_FOR_ثريد_فينيش_مهلة` | `ptvsd.wrapper.WAIT_FOR_THREAD_FINISH_TIMEOUT` | ثابت |
| `بتفسد_ميساجينج_جسون_IO_تدفق_MAX_BODY_SIZE` | `ptvsd.messaging.JsonIOStream.MAX_BODY_SIZE` | ثابت |
