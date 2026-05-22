import 'dart:math' as math;

import 'package:flutter/material.dart';

void main() {
  runApp(const BankingCloneApp());
}

class BankingCloneApp extends StatelessWidget {
  const BankingCloneApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'GiroDirekt',
      theme: ThemeData(useMaterial3: true, fontFamily: 'Roboto'),
      home: const FaceIdGate(),
    );
  }
}

class FaceIdGate extends StatefulWidget {
  const FaceIdGate({super.key});

  @override
  State<FaceIdGate> createState() => _FaceIdGateState();
}

class _FaceIdGateState extends State<FaceIdGate> {
  bool _unlocked = false;

  void _handleCompleted() {
    if (!mounted || _unlocked) return;

    Future.delayed(const Duration(milliseconds: 260), () {
      if (!mounted) return;
      setState(() {
        _unlocked = true;
      });
    });
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedSwitcher(
      duration: const Duration(milliseconds: 420),
      switchInCurve: Curves.easeOut,
      switchOutCurve: Curves.easeIn,
      child: _unlocked
          ? const HomePage()
          : Scaffold(
              key: const ValueKey("face-id"),
              backgroundColor: Colors.white,
              body: LayoutBuilder(
                builder: (context, constraints) {
                  final width = constraints.maxWidth;
                  final height = constraints.maxHeight;
                  final logoSize = _splashLogoSize(width);
                  final logoCenterY = _splashLogoCenterY(height);
                  final faceIdTop = logoCenterY + logoSize / 2 + width * 0.065;

                  return Stack(
                    children: [
                      const Positioned.fill(
                        child: ColoredBox(color: Colors.white),
                      ),
                      Positioned(
                        top: logoCenterY - logoSize / 2,
                        left: 0,
                        right: 0,
                        child: Center(
                          child: _SplashSparkasseLogo(size: logoSize),
                        ),
                      ),
                      Positioned(
                        top: faceIdTop,
                        left: 0,
                        right: 0,
                        child: Center(
                          child: FaceIdUnlockAnimation(
                            onCompleted: _handleCompleted,
                          ),
                        ),
                      ),
                    ],
                  );
                },
              ),
            ),
    );
  }
}

double _splashLogoSize(double screenWidth) => math.min(screenWidth * 0.142, 64);

double _splashLogoCenterY(double screenHeight) => screenHeight * 0.259;

class _SplashSparkasseLogo extends StatelessWidget {
  final double size;

  const _SplashSparkasseLogo({required this.size});

  @override
  Widget build(BuildContext context) {
    return ClipOval(
      child: Image.asset(
        'assets/sparkalogofertig.png',
        width: size,
        height: size,
        fit: BoxFit.cover,
      ),
    );
  }
}

class FaceIdUnlockAnimation extends StatefulWidget {
  final VoidCallback? onCompleted;

  const FaceIdUnlockAnimation({super.key, this.onCompleted});

  @override
  State<FaceIdUnlockAnimation> createState() => _FaceIdUnlockAnimationState();
}

class _FaceIdUnlockAnimationState extends State<FaceIdUnlockAnimation>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;
  late final Animation<double> _faceOpacity;
  late final Animation<double> _faceScale;
  late final Animation<double> _circleOpacity;
  late final Animation<double> _greenRotation;
  late final Animation<double> _blueRotation;
  late final Animation<double> _purpleRotation;
  late final Animation<double> _checkProgress;

  @override
  void initState() {
    super.initState();

    _controller = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 2800),
    );

    _faceOpacity = Tween<double>(begin: 1, end: 0).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.08, 0.55, curve: Curves.easeOut),
      ),
    );

    _faceScale = Tween<double>(begin: 1, end: 1.2).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.08, 0.45, curve: Curves.easeOut),
      ),
    );

    _circleOpacity = Tween<double>(begin: 0, end: 1).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.05, 0.24, curve: Curves.easeOut),
      ),
    );

    _greenRotation = Tween<double>(begin: 0, end: 1).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.10, 0.82, curve: Curves.easeInOutCubic),
      ),
    );

    _blueRotation = Tween<double>(begin: 0, end: 1).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.12, 0.84, curve: Curves.easeInOutCubic),
      ),
    );

    _purpleRotation = Tween<double>(begin: 0, end: 1).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.14, 0.86, curve: Curves.easeInOutCubic),
      ),
    );

    _checkProgress = Tween<double>(begin: 0, end: 1).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.78, 1.0, curve: Curves.easeOutCubic),
      ),
    );

    _controller.forward();
    _controller.addStatusListener((status) {
      if (status == AnimationStatus.completed) {
        widget.onCompleted?.call();
      }
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  Matrix4 _rotateX(double turns) {
    return Matrix4.identity()
      ..setEntry(3, 2, 0.0018)
      ..rotateX(turns * 2 * math.pi);
  }

  Matrix4 _rotateY(double turns) {
    return Matrix4.identity()
      ..setEntry(3, 2, 0.0018)
      ..rotateY(turns * 2 * math.pi);
  }

  Matrix4 _rotateXY(double turns) {
    return Matrix4.identity()
      ..setEntry(3, 2, 0.0018)
      ..rotateX(turns * 2 * math.pi)
      ..rotateY(turns * 2 * math.pi);
  }

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: 92,
      height: 92,
      child: AnimatedBuilder(
        animation: _controller,
        builder: (context, child) {
          final completed = _controller.value > 0.78;

          return Stack(
            alignment: Alignment.center,
            children: [
              Opacity(
                opacity: _circleOpacity.value,
                child: Transform(
                  alignment: Alignment.center,
                  transform: _rotateX(_greenRotation.value),
                  child: const _FaceCircle(color: Color(0xff88ef88)),
                ),
              ),
              Opacity(
                opacity: _circleOpacity.value,
                child: Transform(
                  alignment: Alignment.center,
                  transform: _rotateY(_blueRotation.value),
                  child: const _FaceCircle(color: Color(0xff0aaaf7)),
                ),
              ),
              Opacity(
                opacity: _circleOpacity.value,
                child: Transform(
                  alignment: Alignment.center,
                  transform: _rotateXY(_purpleRotation.value),
                  child: _FaceCircle(
                    color: completed ? Colors.white : const Color(0xffea54ea),
                  ),
                ),
              ),
              Opacity(
                opacity: _faceOpacity.value,
                child: Transform.scale(
                  scale: _faceScale.value,
                  child: const _FaceIdGlyph(),
                ),
              ),
              CustomPaint(
                size: const Size(56, 56),
                painter: _CheckPainter(progress: _checkProgress.value),
              ),
            ],
          );
        },
      ),
    );
  }
}

class _FaceCircle extends StatelessWidget {
  final Color color;

  const _FaceCircle({required this.color});

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 82,
      height: 82,
      decoration: BoxDecoration(
        shape: BoxShape.circle,
        border: Border.all(color: color, width: 3),
      ),
    );
  }
}

class _FaceIdGlyph extends StatelessWidget {
  const _FaceIdGlyph();

  @override
  Widget build(BuildContext context) {
    return CustomPaint(
      size: const Size(58, 58),
      painter: _FaceIdGlyphPainter(),
    );
  }
}

class _FaceIdGlyphPainter extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = const Color(0xffaaaaaa)
      ..strokeWidth = 3.2
      ..strokeCap = StrokeCap.round
      ..strokeJoin = StrokeJoin.round
      ..style = PaintingStyle.stroke;

    final w = size.width;
    final h = size.height;

    canvas.drawLine(
      Offset(w * 0.22, h * 0.34),
      Offset(w * 0.22, h * 0.20),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.22, h * 0.20),
      Offset(w * 0.36, h * 0.20),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.78, h * 0.34),
      Offset(w * 0.78, h * 0.20),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.78, h * 0.20),
      Offset(w * 0.64, h * 0.20),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.22, h * 0.66),
      Offset(w * 0.22, h * 0.80),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.22, h * 0.80),
      Offset(w * 0.36, h * 0.80),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.78, h * 0.66),
      Offset(w * 0.78, h * 0.80),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.78, h * 0.80),
      Offset(w * 0.64, h * 0.80),
      paint,
    );

    canvas.drawLine(
      Offset(w * 0.39, h * 0.42),
      Offset(w * 0.39, h * 0.45),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.61, h * 0.42),
      Offset(w * 0.61, h * 0.45),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.50, h * 0.40),
      Offset(w * 0.50, h * 0.58),
      paint,
    );
    canvas.drawLine(
      Offset(w * 0.50, h * 0.58),
      Offset(w * 0.44, h * 0.58),
      paint,
    );

    final smile = Path()
      ..moveTo(w * 0.36, h * 0.68)
      ..quadraticBezierTo(w * 0.50, h * 0.78, w * 0.64, h * 0.68);
    canvas.drawPath(smile, paint);
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}

class _CheckPainter extends CustomPainter {
  final double progress;

  const _CheckPainter({required this.progress});

  @override
  void paint(Canvas canvas, Size size) {
    if (progress <= 0) return;

    final paint = Paint()
      ..color = const Color(0xff88ef88)
      ..strokeWidth = 5
      ..strokeCap = StrokeCap.round
      ..strokeJoin = StrokeJoin.round
      ..style = PaintingStyle.stroke;

    final path = Path()
      ..moveTo(size.width * 0.22, size.height * 0.54)
      ..lineTo(size.width * 0.43, size.height * 0.73)
      ..lineTo(size.width * 0.80, size.height * 0.30);

    final metric = path.computeMetrics().first;
    final animatedPath = metric.extractPath(0, metric.length * progress);
    canvas.drawPath(animatedPath, paint);
  }

  @override
  bool shouldRepaint(covariant _CheckPainter oldDelegate) {
    return oldDelegate.progress != progress;
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  String _lastUpdatedText = "Vor 4 Stunden aktualisiert";
  double _pullDistance = 0;
  bool _isRefreshing = false;

  Future<void> _refreshTransactions() async {
    if (_isRefreshing) return;

    final holdDistance = MediaQuery.of(context).size.height * 0.08;

    setState(() {
      _isRefreshing = true;
      _pullDistance = holdDistance;
    });

    await Future.delayed(const Duration(milliseconds: 900));

    if (!mounted) return;

    setState(() {
      _lastUpdatedText = "Gerade eben aktualisiert";
    });

    await Future.delayed(const Duration(milliseconds: 350));

    if (!mounted) return;

    setState(() {
      _isRefreshing = false;
      _pullDistance = 0;
    });
  }

  bool _handleHomeScrollNotification(ScrollNotification notification) {
    if (_isRefreshing) return false;

    final triggerDistance = MediaQuery.of(context).size.height * 0.08;
    final maxPullDistance = MediaQuery.of(context).size.height * 0.08;

    if (notification is OverscrollNotification &&
        notification.metrics.pixels <= notification.metrics.minScrollExtent &&
        notification.overscroll < 0) {
      const dragResistance = 0.225;

      final nextPullDistance =
          (_pullDistance - notification.overscroll * dragResistance).clamp(
        0.0,
        maxPullDistance,
      );

      setState(() {
        _pullDistance = nextPullDistance;
      });

      if (nextPullDistance >= triggerDistance) {
        _refreshTransactions();
      }
    }

    if (notification is ScrollEndNotification && _pullDistance > 0) {
      setState(() {
        _pullDistance = 0;
      });
    }

    return false;
  }

  double _refreshSpinnerProgress(BuildContext context) {
    final rawProgress =
        (_pullDistance / (MediaQuery.of(context).size.height * 0.075)).clamp(
      0.0,
      1.0,
    );

    if (rawProgress <= 0.30) {
      return rawProgress;
    }

    const spokeCount = 8;
    final filledSpokes = (rawProgress * spokeCount).floor();
    final boostedSpokes = (filledSpokes - 2).clamp(0, spokeCount);
    final speedMultiplier = 1.0 + boostedSpokes * 0.20;

    return (0.30 + (rawProgress - 0.30) * speedMultiplier).clamp(0.0, 1.0);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.white,
      body: Column(
        children: [
          Container(
            width: double.infinity,
            color: const Color(0xffefefef),
            child: SafeArea(
              bottom: false,
              child: Padding(
                padding: const EdgeInsets.only(
                  left: 22,
                  right: 22,
                  top: 4,
                  bottom: 5,
                ),
                child: Column(
                  children: [
                    Row(
                      children: [
                        Transform.translate(
                          offset: const Offset(-5.8, 0),
                          child: const _HeaderBackArrow(),
                        ),
                        const Spacer(),
                        ClipOval(
                          child: Image.asset(
                            'assets/sparkalogofertig.png',
                            width: 41,
                            height: 41,
                            fit: BoxFit.cover,
                          ),
                        ),
                        const Spacer(),
                        const SizedBox(width: 29),
                      ],
                    ),
                    const SizedBox(height: 2),
                    const Text(
                      "GiroDirekt",
                      style: TextStyle(
                        fontSize: 15.75,
                        fontWeight: FontWeight.w500,
                        color: Colors.black,
                        letterSpacing: -0.2,
                      ),
                    ),
                    const SizedBox(height: 0),
                    const Text(
                      "14.213,16 €",
                      style: TextStyle(
                        fontSize: 23,
                        fontWeight: FontWeight.w600,
                        color: Color(0xff255900),
                        letterSpacing: -0.5,
                      ),
                    ),
                    const SizedBox(height: 2),
                    Text(
                      _lastUpdatedText,
                      style: TextStyle(
                        fontSize: 14,
                        fontWeight: FontWeight.w400,
                        color: Colors.grey.shade800,
                      ),
                    ),
                  ],
                ),
              ),
            ),
          ),
          Expanded(
            child: Stack(
              children: [
                NotificationListener<OverscrollIndicatorNotification>(
                  onNotification: (notification) {
                    notification.disallowIndicator();
                    return false;
                  },
                  child: NotificationListener<ScrollNotification>(
                    onNotification: _handleHomeScrollNotification,
                    child: AnimatedPadding(
                      duration: _pullDistance == 0
                          ? const Duration(milliseconds: 220)
                          : Duration.zero,
                      curve: Curves.easeOut,
                      padding: EdgeInsets.only(top: _pullDistance),
                      child: ListView(
                        physics: const AlwaysScrollableScrollPhysics(
                          parent: ClampingScrollPhysics(),
                        ),
                        padding: EdgeInsets.zero,
                        children: [
                          const SizedBox(height: 22),
                          Padding(
                            padding: const EdgeInsets.symmetric(horizontal: 22),
                            child: Row(
                              children: [
                                const Expanded(
                                  child: Text(
                                    "Schnellzugriffe",
                                    style: TextStyle(
                                      fontSize: 13.8,
                                      fontWeight: FontWeight.w600,
                                      color: Color(0xff4a4a4a),
                                    ),
                                  ),
                                ),
                                RichText(
                                  text: const TextSpan(
                                    style: TextStyle(
                                      fontSize: 15.3,
                                      color: Color(0xff003264),
                                      fontWeight: FontWeight.w400,
                                    ),
                                    children: [
                                      TextSpan(
                                        text: "Alle anzei",
                                        style: TextStyle(
                                          decoration: TextDecoration.underline,
                                          decorationColor: Color(0xff003264),
                                          decorationThickness: 1,
                                        ),
                                      ),
                                      TextSpan(text: "g"),
                                      TextSpan(
                                        text: "en",
                                        style: TextStyle(
                                          decoration: TextDecoration.underline,
                                          decorationColor: Color(0xff003264),
                                          decorationThickness: 1,
                                        ),
                                      ),
                                    ],
                                  ),
                                ),
                              ],
                            ),
                          ),
                          const SizedBox(height: 18),
                          SizedBox(
                            height: 120,
                            child: ListView(
                              scrollDirection: Axis.horizontal,
                              padding: const EdgeInsets.only(left: 22),
                              children: [
                                const QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/send_money_normalized.png',
                                  label: "Geld senden",
                                ),
                                const QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/account_details_normalized.png',
                                  label: "Kontodetails",
                                ),
                                QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/transaction_search_normalized.png',
                                  label: "Umsätze\nsuchen",
                                  onTap: () =>
                                      _showTransactionSearchSheet(context),
                                ),
                                const QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/standing_orders_normalized.png',
                                  label: "Daueraufträge",
                                ),
                                const QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/scheduled_transfers_normalized.png',
                                  label: "Terminüber-\nweisungen",
                                ),
                                const QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/templates_normalized.png',
                                  label: "Vorlagen",
                                ),
                                const QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/phone_topup_normalized.png',
                                  label: "Handy\naufladen",
                                ),
                                const QuickAction(
                                  iconAsset:
                                      'assets/quick_actions/refresh_transactions_normalized.png',
                                  label: "Umsätze\naktualisieren",
                                ),
                              ],
                            ),
                          ),
                          const SizedBox(height: 28),
                          const Padding(
                            padding: EdgeInsets.only(left: 24, bottom: 10),
                            child: Text(
                              "Vorgemerkt",
                              style: TextStyle(
                                fontSize: 13.8,
                                fontWeight: FontWeight.w600,
                                color: Color(0xff4a4a4a),
                              ),
                            ),
                          ),
                          Container(
                            margin: const EdgeInsets.symmetric(horizontal: 22),
                            padding: const EdgeInsets.symmetric(
                              horizontal: 14,
                              vertical: 16,
                            ),
                            decoration: BoxDecoration(
                              color: Colors.white,
                              borderRadius: BorderRadius.circular(16),
                              border: Border.all(
                                color: const Color(0xffdddddd),
                              ),
                              boxShadow: [
                                BoxShadow(
                                  color: Colors.black.withValues(alpha: 0.06),
                                  blurRadius: 16,
                                  spreadRadius: 0.8,
                                  offset: const Offset(0, 5),
                                ),
                              ],
                            ),
                            child: Row(
                              crossAxisAlignment: CrossAxisAlignment.center,
                              children: [
                                const Icon(
                                  Icons.keyboard_arrow_down,
                                  size: 26,
                                  color: Colors.black54,
                                ),
                                Transform.translate(
                                  offset: const Offset(14, 0),
                                  child: const Text(
                                    "2 Umsätze",
                                    style: TextStyle(
                                      fontSize: 15.3,
                                      fontWeight: FontWeight.w600,
                                    ),
                                  ),
                                ),
                                const Spacer(),
                                const Padding(
                                  padding: EdgeInsets.only(right: 10),
                                  child: Text(
                                    "-189,55 €",
                                    style: TextStyle(
                                      fontSize: 15.3,
                                      fontWeight: FontWeight.w600,
                                    ),
                                  ),
                                ),
                              ],
                            ),
                          ),
                          const SizedBox(height: 30),
                          ..._homeGroup("Heute", _todayTransactions),
                          ..._homeGroup("Gestern", _yesterdayTransactions),
                          ..._homeGroup("15.05.2026", _may15Transactions),
                          ..._homeGroup("13.05.2026", _may13Transactions),
                          ..._homeGroup("11.05.2026", _may11Transactions),
                          ..._homeGroup("08.05.2026", _may08Transactions),
                          ..._homeGroup("07.05.2026", _may07Transactions),
                          ..._homeGroup("06.05.2026", _may06Transactions),
                          ..._homeGroup("05.05.2026", _may05Transactions),
                          ..._homeGroup("04.05.2026", _may04Transactions),
                          monthTitle("April 2026"),
                          dateTitleAfterMonth("30.04.2026"),
                          transactionContainer(
                            _april30Transactions.map(transactionTile).toList(),
                          ),
                          dateTitle("29.04.2026"),
                          transactionContainer(
                            _april29Transactions.map(transactionTile).toList(),
                          ),
                          dateTitle("28.04.2026"),
                          transactionContainer(
                            _april28Transactions.map(transactionTile).toList(),
                          ),
                          dateTitle("27.04.2026"),
                          transactionContainer(
                            _april27Transactions.map(transactionTile).toList(),
                          ),
                          const SizedBox(height: 30),
                        ],
                      ),
                    ),
                  ),
                ),
                if (_pullDistance > 8 || _isRefreshing)
                  Positioned(
                    top: 24,
                    left: 0,
                    right: 0,
                    child: Center(
                      child: _BankRefreshSpinner(
                        progress: _refreshSpinnerProgress(context),
                        spinning: _isRefreshing,
                      ),
                    ),
                  ),
              ],
            ),
          ),
        ],
      ),
      bottomNavigationBar: const _BottomNavigationAssetBar(),
    );
  }

  static List<Widget> _homeGroup(String title, List<_HomeTransaction> items) {
    return [
      sectionTitle(title),
      transactionContainer(items.map(transactionTile).toList()),
    ];
  }

  static Widget sectionTitle(String text) {
    return Padding(
      padding: const EdgeInsets.only(left: 24, bottom: 10, top: 8),
      child: Text(
        text,
        style: const TextStyle(
          fontSize: 13.8,
          fontWeight: FontWeight.w600,
          color: Color(0xff4a4a4a),
        ),
      ),
    );
  }

  static Widget monthTitle(String text) {
    return Padding(
      padding: const EdgeInsets.only(left: 24, bottom: 2, top: 8),
      child: Text(
        text,
        style: const TextStyle(
          fontSize: 18.6,
          fontWeight: FontWeight.w600,
          color: Colors.black87,
        ),
      ),
    );
  }

  static Widget dateTitle(String text) {
    return Padding(
      padding: const EdgeInsets.only(left: 24, bottom: 10, top: 29),
      child: Text(
        text,
        style: const TextStyle(
          fontSize: 13.8,
          fontWeight: FontWeight.w600,
          color: Color(0xff4a4a4a),
        ),
      ),
    );
  }

  static Widget dateTitleAfterMonth(String text) {
    return Padding(
      padding: const EdgeInsets.only(left: 24, bottom: 10, top: 17),
      child: Text(
        text,
        style: const TextStyle(
          fontSize: 13.8,
          fontWeight: FontWeight.w600,
          color: Color(0xff4a4a4a),
        ),
      ),
    );
  }

  static Widget transactionContainer(List<Widget> children) {
    final separatedChildren = <Widget>[];

    for (var i = 0; i < children.length; i++) {
      separatedChildren.add(children[i]);

      if (i != children.length - 1) {
        separatedChildren.add(_transactionDivider());
      }
    }

    return Container(
      margin: const EdgeInsets.symmetric(horizontal: 22),
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(16),
        border: Border.all(color: const Color(0xffdddddd)),
        boxShadow: [
          BoxShadow(
            color: Colors.black.withValues(alpha: 0.06),
            blurRadius: 16,
            spreadRadius: 0.8,
            offset: const Offset(0, 5),
          ),
        ],
      ),
      child: Column(children: separatedChildren),
    );
  }

  static Widget _transactionDivider() {
    return Divider(
      height: 1,
      thickness: 1,
      color: Colors.grey.shade300,
      indent: 14,
      endIndent: 14,
    );
  }

  static Widget transactionTile(_HomeTransaction transaction) {
    return Padding(
      padding: const EdgeInsets.fromLTRB(18, 14, 18, 14),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          transactionLeading(transaction),
          const SizedBox(width: 16),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  transaction.title,
                  maxLines: 1,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(
                    fontSize: 16,
                    fontWeight: FontWeight.w600,
                    height: 1.1,
                  ),
                ),
                const SizedBox(height: 4),
                Row(
                  children: [
                    Expanded(
                      child: Text(
                        transaction.date,
                        style: TextStyle(
                          fontSize: 12,
                          color: Colors.grey.shade700,
                        ),
                      ),
                    ),
                    const SizedBox(width: 10),
                    Expanded(
                      child: Text(
                        transaction.card,
                        style: TextStyle(
                          fontSize: 12,
                          color: Colors.grey.shade700,
                        ),
                      ),
                    ),
                  ],
                ),
                const SizedBox(height: 14),
                Align(
                  alignment: Alignment.centerRight,
                  child: transaction.positive
                      ? Transform.translate(
                          offset: const Offset(8, 0),
                          child: Container(
                            padding: const EdgeInsets.symmetric(
                              horizontal: 10,
                              vertical: 3,
                            ),
                            decoration: BoxDecoration(
                              color: _positiveAmountFrameColor,
                              borderRadius: BorderRadius.circular(30),
                            ),
                            child: Text(
                              transaction.amount,
                              style: const TextStyle(
                                fontSize: 16.2,
                                fontWeight: FontWeight.w500,
                                height: 1.0,
                                color: Color(0xff2f6f00),
                              ),
                            ),
                          ),
                        )
                      : Text(
                          transaction.amount,
                          style: const TextStyle(
                            fontSize: 16.2,
                            fontWeight: FontWeight.w500,
                            height: 1.0,
                            color: Colors.black,
                          ),
                        ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  static Widget transactionLeading(_HomeTransaction transaction) {
    final assetPath = _transactionIconAssetPath(transaction);

    if (assetPath != null) {
      return _transactionAssetIcon(assetPath);
    }

    return const _DashedCircleIcon(size: 42);
  }
}

class _HeaderBackArrow extends StatelessWidget {
  const _HeaderBackArrow();

  @override
  Widget build(BuildContext context) {
    return const SizedBox(
      width: 23.5,
      height: 20.9,
      child: CustomPaint(painter: _HeaderBackArrowPainter()),
    );
  }
}

class _HeaderBackArrowPainter extends CustomPainter {
  const _HeaderBackArrowPainter();

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.black87
      ..strokeWidth = 1.85
      ..strokeCap = StrokeCap.round
      ..strokeJoin = StrokeJoin.round
      ..style = PaintingStyle.stroke;

    final centerY = size.height / 2;
    final path = Path()
      ..moveTo(size.width * 0.08, centerY)
      ..lineTo(size.width * 0.38, size.height * 0.16)
      ..moveTo(size.width * 0.08, centerY)
      ..lineTo(size.width * 0.38, size.height * 0.84)
      ..moveTo(size.width * 0.10, centerY)
      ..lineTo(size.width * 0.94, centerY);

    canvas.drawPath(path, paint);
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}

class _BottomNavigationAssetBar extends StatelessWidget {
  const _BottomNavigationAssetBar();

  @override
  Widget build(BuildContext context) {
    return Container(
      color: const Color(0xffefefef),
      child: SafeArea(
        top: false,
        child: const SizedBox(
          height: 72,
          child: Row(
            children: [
              _BottomNavImage(
                path: 'assets/bottom_nav/start_icon.png',
                label: 'Start',
                iconSize: 34.8,
                bottomInset: 6.4,
              ),
              _BottomNavImage(
                path: 'assets/bottom_nav/products_icon.png',
                label: 'Produkte',
                iconSize: 45.2,
                bottomInset: 6.8,
              ),
              _BottomNavImage(
                path: 'assets/bottom_nav/services_icon.png',
                label: 'Services',
                iconSize: 45.2,
                bottomInset: 6.5,
              ),
              _BottomNavImage(
                path: 'assets/bottom_nav/profile_icon.png',
                label: 'Profil',
                iconSize: 33.9,
                iconOffset: Offset(3.2, 0),
                bottomInset: 0.6,
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class _BottomNavImage extends StatelessWidget {
  final String path;
  final String label;
  final double iconSize;
  final Offset iconOffset;
  final double bottomInset;

  const _BottomNavImage({
    required this.path,
    required this.label,
    required this.iconSize,
    this.iconOffset = Offset.zero,
    required this.bottomInset,
  });

  @override
  Widget build(BuildContext context) {
    return Expanded(
      child: Center(
        child: Transform.translate(
          offset: const Offset(0, -8),
          child: SizedBox(
            height: 68,
            child: Column(
              mainAxisAlignment: MainAxisAlignment.end,
              children: [
                Container(
                  width: 52,
                  height: 45,
                  alignment: Alignment.bottomCenter,
                  color: Colors.transparent,
                  child: Transform.translate(
                    offset: iconOffset + Offset(0, bottomInset),
                    child: Image.asset(
                      path,
                      width: iconSize,
                      fit: BoxFit.contain,
                      filterQuality: FilterQuality.high,
                    ),
                  ),
                ),
                const SizedBox(height: 1.5),
                SizedBox(
                  height: 21,
                  child: Center(
                    child: Text(
                      label,
                      maxLines: 1,
                      textAlign: TextAlign.center,
                      style: const TextStyle(
                        color: Color(0xff4f4f4f),
                        fontSize: 12.15,
                        fontWeight: FontWeight.w600,
                        height: 1.0,
                      ),
                    ),
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

class QuickAction extends StatelessWidget {
  final String iconAsset;
  final String label;
  final VoidCallback? onTap;

  const QuickAction({
    super.key,
    required this.iconAsset,
    required this.label,
    this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: Container(
        width: 90,
        margin: const EdgeInsets.only(right: 10),
        child: Column(
          children: [
            SizedBox(
              width: 66,
              height: 66,
              child: Image.asset(
                iconAsset,
                fit: BoxFit.contain,
                filterQuality: FilterQuality.high,
              ),
            ),
            const SizedBox(height: 10),
            Text(
              label,
              textAlign: TextAlign.center,
              style: const TextStyle(
                fontSize: 13,
                fontWeight: FontWeight.w500,
                height: 1.1,
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class _HomeTransaction {
  final IconData? icon;
  final String? logo;
  final String title;
  final String date;
  final String card;
  final String amount;
  final bool emptyCircle;
  final bool positive;

  const _HomeTransaction({
    this.icon,
    this.logo,
    required this.title,
    required this.date,
    required this.card,
    required this.amount,
    this.emptyCircle = false,
    this.positive = false,
  });
}

const List<_HomeTransaction> _todayTransactions = [
  _HomeTransaction(
    logo: "aral",
    title: "ARAL Leipzig Lindenthal Zum Apel...",
    date: "2026-05-18T18:07",
    card: "Debitk.0 2029-12",
    amount: "-84,72 €",
  ),
  _HomeTransaction(
    icon: Icons.checkroom,
    title: "BREUNINGER //Leipzig/DE",
    date: "2026-05-18T12:42",
    card: "Debitk.0 2029-12",
    amount: "-199,99 €",
  ),
  _HomeTransaction(
    icon: Icons.restaurant,
    title: "Pizzeria Roma/Jahnallee 9/Leipzig/...",
    date: "2026-05-17T15:43",
    card: "Debitk.0 2029-12",
    amount: "-12,00 €",
  ),
];

const List<_HomeTransaction> _yesterdayTransactions = [
  _HomeTransaction(
    icon: Icons.restaurant,
    title: "Mensa/Karl-Heine-Str. 89/Leipzig/...",
    date: "2026-05-15T21:00",
    card: "Debitk.0 2029-12",
    amount: "-36,65 €",
  ),
  _HomeTransaction(
    icon: Icons.restaurant,
    title: "Mensa/Karl-Heine-Str. 89/Leipzig/...",
    date: "2026-05-16T21:33",
    card: "Debitk.0 2029-12",
    amount: "-14,48 €",
  ),
  _HomeTransaction(
    icon: Icons.restaurant,
    title: "Harjeet Singh/Waldstrasse 5/Leipz...",
    date: "2026-05-17T19:26",
    card: "Debitk.0 2029-12",
    amount: "-24,60 €",
  ),
  _HomeTransaction(
    logo: "rewe",
    title: "REWE SAGT DANKE. 42655827/An...",
    date: "2026-05-15T21:24",
    card: "Debitk.0 2029-12",
    amount: "-13,47 €",
  ),
  _HomeTransaction(
    logo: "telefonica",
    title: "Telefonica Germany GmbH + Co. OHG",
    date: "Kd-Nr.: 6118653001",
    card: "Rg-Nr.: 1557606520/8",
    amount: "-4,99 €",
  ),
  _HomeTransaction(
    icon: Icons.wine_bar_outlined,
    title: "LS Wolkezwei/Volbedingstrasse 2/...",
    date: "2026-05-14T18:18",
    card: "Debitk.0 2029-12",
    amount: "-5,00 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Stadt Leipzig",
    date: "32.40.10.0260396926-GMDATUM",
    card: "17.05.2026, 21.54 UHR",
    amount: "-25,00 €",
  ),
];

const List<_HomeTransaction> _may15Transactions = [
  _HomeTransaction(
    emptyCircle: true,
    title: "Klarna Bank AB (publ)",
    date: "XA4ZVK0BE2N0D0IHSTTHODP8XB",
    card: "ZENX GLOBAL TECHNOLOGY LIMITED",
    amount: "-37,27 €",
  ),
  _HomeTransaction(
    icon: Icons.restaurant,
    title: "Mensa/Karl-Heine-Str. 89/Leipzig/...",
    date: "2026-05-13T22:29",
    card: "Debitk.0 2029-12",
    amount: "-37,50 €",
  ),
  _HomeTransaction(
    logo: "aral",
    title: "ARAL Leipzig Lindenthal Zum Apel...",
    date: "2026-05-13T11:40",
    card: "Debitk.0 2029-12",
    amount: "-10,00 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Konsum Leipzig 3267",
    date: "ELV54365377 12.05 15.22 ME0",
    card: "",
    amount: "-1,55 €",
  ),
  _HomeTransaction(
    icon: Icons.restaurant,
    title: "Mensa/Karl-Heine-Str. 89/Leipzig/...",
    date: "2026-05-12T22:58",
    card: "Debitk.0 2029-12",
    amount: "-19,84 €",
  ),
];

const List<_HomeTransaction> _may13Transactions = [
  _HomeTransaction(
    icon: Icons.shopping_cart_outlined,
    title: "LEIPZIG 19/LESSINGSTR. 32/LEIPZI...",
    date: "2026-05-12T15:17",
    card: "Debitk.0 2029-12",
    amount: "-2,90 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Jonathan Westmüller",
    date: "85/26 JW07",
    card: "DATUM 13.05.2026, 10.58 UHR",
    amount: "-300,00 €",
  ),
];

const List<_HomeTransaction> _may11Transactions = [
  _HomeTransaction(
    logo: "esso",
    title: "ESSO STATION//Friedrichroda/DE",
    date: "2026-05-08T10:36",
    card: "Debitk.0 2029-12",
    amount: "-45,87 €",
  ),
  _HomeTransaction(
    logo: "rewe",
    title: "REWE SAGT DANKE. 42659336/Tur...",
    date: "2026-05-08T20:07",
    card: "Debitk.0 2029-12",
    amount: "-22,90 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Riverty Services GmbH",
    date: "S.26.1939931.01.9",
    card: "DATUM 09.05.2026, 12.45 UHR",
    amount: "-37,78 €",
  ),
];

const List<_HomeTransaction> _may08Transactions = [
  _HomeTransaction(
    emptyCircle: true,
    title: "Barmenia Krankenvers. AG",
    date: "Verguetung 00951582",
    card: "",
    amount: "500,00 €",
    positive: true,
  ),
];

const List<_HomeTransaction> _may07Transactions = [
  _HomeTransaction(
    icon: Icons.ev_station,
    title: "GA NR00002737 BLZ86055592 0",
    date: "07.05/14.02UHR L WALDPLA",
    card: "",
    amount: "-45,01 €",
  ),
];

const List<_HomeTransaction> _may06Transactions = [
  _HomeTransaction(
    emptyCircle: true,
    title: "Konsum Leipzig 3264",
    date: "ELV54365276 04.05 10.33 ME0",
    card: "",
    amount: "-15,18 €",
  ),
];

const List<_HomeTransaction> _may05Transactions = [
  _HomeTransaction(
    icon: Icons.shopping_cart_outlined,
    title: "FREIE Service Station//LEIPZIG/DE",
    date: "2026-05-04T13:28",
    card: "Debitk.0 2029-12",
    amount: "-52,04 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Laura Kluge",
    date: "Rechnungs-Nr. 20260100",
    card: "DATUM 04.05.2026, 22.51 UHR",
    amount: "-569,78 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Stephan Tuchscherer",
    date: "DATUM 04.05.2026,",
    card: "22.48 UHR",
    amount: "-55,50 €",
  ),
];

const List<_HomeTransaction> _may04Transactions = [
  _HomeTransaction(
    emptyCircle: true,
    title: "Continentale Krankenversicherung...",
    date: "025571885010002",
    card: "",
    amount: "-33,09 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "DKB",
    date: "6722785117",
    card: "DATUM 03.05.2026, 13.55 UHR",
    amount: "-429,56 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Continentale Krankenversicherung...",
    date: "025571885010002",
    card: "DATUM 03.05.2026, 13.52 UHR",
    amount: "-33,09 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Dr. Reise & Partner",
    date: "Miete",
    card: "DATUM 03.05.2026, 13.50 UHR",
    amount: "-920,00 €",
  ),
  _HomeTransaction(
    logo: "debeka",
    title: "Debeka Kranken-Versicherung-Ver...",
    date: "Service Nr. 8824182.7",
    card: "DATUM 03.05.2026, 13.49 UHR",
    amount: "-453,37 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Stadt Leipzig",
    date: "32.40.10.0260352598-HRDATUM",
    card: "03.05.2026, 13.46 UHR",
    amount: "-25,00 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Stadt Leipzig",
    date: "32.40.10.0269046167-KGDATUM",
    card: "03.05.2026, 13.45 UHR",
    amount: "-55,00 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Stadtverwaltung Gotha",
    date: "82767347",
    card: "DATUM 03.05.2026, 13.44 UHR",
    amount: "-30,00 €",
  ),
];

const List<_HomeTransaction> _april30Transactions = [
  _HomeTransaction(
    logo: "sparkasse",
    title: "Entgeltabrechnung",
    date: "",
    card: "siehe Anlage",
    amount: "-5,95 €",
  ),
  _HomeTransaction(
    icon: Icons.shopping_cart_outlined,
    title: "KAUFL Service Station//LEIPZIG/DE",
    date: "2026-04-29T11:00",
    card: "Debitk.0 2029-12",
    amount: "-64,32 €",
  ),
  _HomeTransaction(
    icon: Icons.bakery_dining_outlined,
    title: "Baeckerei Viktoria Reinke//Friedric...",
    date: "2026-04-29T14:48",
    card: "Debitk.0 2029-12",
    amount: "-5,60 €",
  ),
];

const List<_HomeTransaction> _april29Transactions = [
  _HomeTransaction(
    emptyCircle: true,
    title: "Klarna Bank AB (publ)",
    date: "XA5DUDMV1XJYJPUIQKEN70LUXB",
    card: "Back Market, 8ffd665d-f547-43ac-a511-1e27f4e50a08",
    amount: "-172,99 €",
  ),
  _HomeTransaction(
    logo: "aldi",
    title: "ALDI SAGT DANKE 21 008//Leipzig/...",
    date: "2026-04-28T12:07",
    card: "Debitk.0 2029-12",
    amount: "-8,67 €",
  ),
];

const List<_HomeTransaction> _april28Transactions = [
  _HomeTransaction(
    emptyCircle: true,
    title: "ONESTY Finance GmbH",
    date: "Gehaltsabrechnung 04/26",
    card: "",
    amount: "11.380,52 €",
    positive: true,
  ),
  _HomeTransaction(
    icon: Icons.restaurant,
    title: "Mensa/Karl-Heine-Str. 89/Leipzig/...",
    date: "2026-04-26T21:24",
    card: "Debitk.0 2029-12",
    amount: "-40,63 €",
  ),
];

const List<_HomeTransaction> _april27Transactions = [
  _HomeTransaction(
    emptyCircle: true,
    title: "Trade Republic",
    date: "Depot Einzahlung",
    card: "DATUM 27.04.2026, 18.42 UHR",
    amount: "-2.800,00 €",
  ),
  _HomeTransaction(
    logo: "kaufland",
    title: "Kaufland Leipzig-Reudnitz//Leipzi...",
    date: "2026-04-25T18:57",
    card: "Debitk.0 2029-12",
    amount: "-53,29 €",
  ),
  _HomeTransaction(
    logo: "rewe",
    title: "REWE SAGT DANKE. 42655056/Elst...",
    date: "2026-04-24T14:52",
    card: "Debitk.0 2029-12",
    amount: "-31,53 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Rechnung",
    date: "",
    card: "Löschung Überweisung",
    amount: "-0,90 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "DKB",
    date: "6722785117",
    card: "DATUM 26.04.2026, 16.23 UHR",
    amount: "-431,63 €",
  ),
  _HomeTransaction(
    logo: "freenet",
    title: "Freenet",
    date: "DATUM 26.04.2026,",
    card: "16.22 UHR",
    amount: "-13,05 €",
  ),
  _HomeTransaction(
    emptyCircle: true,
    title: "Eleonora Reichenbach",
    date: "DATUM 26.04.2026,",
    card: "16.21 UHR",
    amount: "-135,00 €",
  ),
];

const String _transactionIconBasePath = 'assets/transaction_icons';
const Color _positiveAmountFrameColor = Color(0xffd5e7c1);

bool _usesTallPositiveFrame(String title) {
  return title == "Barmenia Krankenvers. AG" || title == "ONESTY Finance GmbH";
}

Widget _transactionAssetIcon(String assetPath, {double size = 42}) {
  return SizedBox(
    width: size,
    height: size,
    child: Image.asset(assetPath, fit: BoxFit.contain),
  );
}

String? _transactionIconAssetPath(_HomeTransaction transaction) {
  if (transaction.emptyCircle) return null;

  switch (transaction.logo) {
    case "rewe":
      return "$_transactionIconBasePath/rewe.jpeg";
    case "telefonica":
      return "$_transactionIconBasePath/telefonica.jpeg";
    case "aral":
      return "$_transactionIconBasePath/aral.jpeg";
    case "esso":
      return "$_transactionIconBasePath/esso.jpeg";
    case "debeka":
      return "$_transactionIconBasePath/debeka.jpeg";
    case "sparkasse":
      return "assets/sparkalogofertig.png";
    case "aldi":
      return "$_transactionIconBasePath/aldi.jpeg";
    case "kaufland":
      return "$_transactionIconBasePath/kaufland.jpeg";
    case "freenet":
      return "$_transactionIconBasePath/freenet.jpeg";
    case "total":
      return "$_transactionIconBasePath/total.jpeg";
  }

  switch (transaction.icon) {
    case Icons.checkroom:
      return "$_transactionIconBasePath/shirt.jpeg";
    case Icons.restaurant:
      return "$_transactionIconBasePath/restaurant.jpeg";
    case Icons.wine_bar_outlined:
      return "$_transactionIconBasePath/wine.jpeg";
    case Icons.shopping_cart_outlined:
      return "$_transactionIconBasePath/shopping_cart.jpeg";
    case Icons.ev_station:
      return "$_transactionIconBasePath/building.jpeg";
  }

  return null;
}

void _showTransactionSearchSheet(BuildContext context) {
  showModalBottomSheet<void>(
    context: context,
    isScrollControlled: true,
    backgroundColor: Colors.transparent,
    builder: (_) => const _TransactionSearchSheet(),
  );
}

class _SearchTransaction {
  final String groupTitle;
  final String? groupDate;
  final String title;
  final String subtitle;
  final String detail;
  final String amount;
  final String? iconAssetPath;
  final bool positive;
  final bool emptyCircle;

  const _SearchTransaction({
    required this.groupTitle,
    this.groupDate,
    required this.title,
    required this.subtitle,
    this.detail = "",
    required this.amount,
    this.iconAssetPath,
    this.positive = false,
    this.emptyCircle = false,
  });

  String get groupKey => "$groupTitle|${groupDate ?? ""}";

  bool matches(List<String> terms) {
    final haystack =
        "$groupTitle $groupDate $title $subtitle $detail $amount".toLowerCase();
    return terms.every((term) => haystack.contains(term));
  }
}

final List<_SearchTransaction> _todaySearchTransactions = _searchFromHomeGroup(
  "Heute",
  _todayTransactions,
);
final List<_SearchTransaction> _yesterdaySearchTransactions =
    _searchFromHomeGroup("Gestern", _yesterdayTransactions);
final List<_SearchTransaction> _may15SearchTransactions = _searchFromHomeGroup(
  "15.05.2026",
  _may15Transactions,
);
final List<_SearchTransaction> _may13SearchTransactions = _searchFromHomeGroup(
  "13.05.2026",
  _may13Transactions,
);
final List<_SearchTransaction> _may11SearchTransactions = _searchFromHomeGroup(
  "11.05.2026",
  _may11Transactions,
);
final List<_SearchTransaction> _may08SearchTransactions = _searchFromHomeGroup(
  "08.05.2026",
  _may08Transactions,
);
final List<_SearchTransaction> _may07SearchTransactions = _searchFromHomeGroup(
  "07.05.2026",
  _may07Transactions,
);
final List<_SearchTransaction> _may06SearchTransactions = _searchFromHomeGroup(
  "06.05.2026",
  _may06Transactions,
);
final List<_SearchTransaction> _may05SearchTransactions = _searchFromHomeGroup(
  "05.05.2026",
  _may05Transactions,
);
final List<_SearchTransaction> _may04SearchTransactions = _searchFromHomeGroup(
  "04.05.2026",
  _may04Transactions,
);
final List<_SearchTransaction> _april30SearchTransactions =
    _searchFromHomeGroup(
  "April 2026",
  _april30Transactions,
  groupDate: "30.04.2026",
);
final List<_SearchTransaction> _april29SearchTransactions =
    _searchFromHomeGroup(
  "April 2026",
  _april29Transactions,
  groupDate: "29.04.2026",
);
final List<_SearchTransaction> _april28SearchTransactions =
    _searchFromHomeGroup(
  "April 2026",
  _april28Transactions,
  groupDate: "28.04.2026",
);
final List<_SearchTransaction> _april27SearchTransactions =
    _searchFromHomeGroup(
  "April 2026",
  _april27Transactions,
  groupDate: "27.04.2026",
);

List<_SearchTransaction> _searchFromHomeGroup(
  String groupTitle,
  List<_HomeTransaction> transactions, {
  String? groupDate,
}) {
  return transactions.map((transaction) {
    final iconAssetPath = _transactionIconAssetPath(transaction);

    return _SearchTransaction(
      groupTitle: groupTitle,
      groupDate: groupDate,
      title: transaction.title,
      subtitle: _searchSubtitleForHomeTransaction(transaction),
      detail: "",
      amount: transaction.amount,
      iconAssetPath: iconAssetPath,
      positive: transaction.positive,
      emptyCircle: iconAssetPath == null,
    );
  }).toList();
}

String _searchSubtitleForHomeTransaction(_HomeTransaction transaction) {
  if (transaction.date.isEmpty) return transaction.card;
  if (transaction.card.isEmpty) return transaction.date;

  return "${transaction.date}     ${transaction.card}";
}

final List<_SearchTransaction> _defaultSearchTransactions = [
  ..._todaySearchTransactions,
  ..._yesterdaySearchTransactions,
  ..._may15SearchTransactions,
  ..._may13SearchTransactions,
  ..._may11SearchTransactions,
  ..._may08SearchTransactions,
  ..._may07SearchTransactions,
  ..._may06SearchTransactions,
  ..._may05SearchTransactions,
  ..._may04SearchTransactions,
  ..._april30SearchTransactions,
  ..._april29SearchTransactions,
  ..._april28SearchTransactions,
  ..._april27SearchTransactions,
];

const List<_SearchTransaction> _onestySearchTransactions = [
  _SearchTransaction(
    groupTitle: "März 2026",
    groupDate: "27.03.2026",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 03/26",
    amount: "9.612,81 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Februar 2026",
    groupDate: "27.02.2026",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 02/26",
    amount: "14.908,76 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Januar 2026",
    groupDate: "28.01.2026",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 01/26",
    amount: "7.549,87 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Dezember 2025",
    groupDate: "27.12.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 12/25",
    amount: "10.266,41 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "November 2025",
    groupDate: "27.11.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 11/25",
    amount: "13.807,90 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Oktober 2025",
    groupDate: "27.10.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 10/25",
    amount: "7.951,18 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "September 2025",
    groupDate: "27.09.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 09/25",
    amount: "10.663,29 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "August 2025",
    groupDate: "27.08.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 08/25",
    amount: "6.488,10 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Juli 2025",
    groupDate: "27.07.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 07/25",
    amount: "9.640,82 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Juni 2025",
    groupDate: "27.06.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 06/25",
    amount: "11.731,16 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Mai 2025",
    groupDate: "27.05.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 05/25",
    amount: "9.508,24 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "April 2025",
    groupDate: "27.04.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 04/25",
    amount: "11.380,52 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "März 2025",
    groupDate: "27.03.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 03/25",
    amount: "14.710,61 €",
    positive: true,
    emptyCircle: true,
  ),
  _SearchTransaction(
    groupTitle: "Februar 2025",
    groupDate: "27.02.2025",
    title: "ONESTY Finance GmbH",
    subtitle: "Gehaltsabrechnung 02/25",
    amount: "8.438,22 €",
    positive: true,
    emptyCircle: true,
  ),
];

final List<_SearchTransaction> _allSearchTransactions = [
  ..._defaultSearchTransactions,
  ..._onestySearchTransactions,
];

class _TransactionSearchSheet extends StatefulWidget {
  const _TransactionSearchSheet();

  @override
  State<_TransactionSearchSheet> createState() =>
      _TransactionSearchSheetState();
}

class _TransactionSearchSheetState extends State<_TransactionSearchSheet> {
  static const Duration _searchTransitionDuration = Duration(milliseconds: 620);
  static const Curve _searchTransitionCurve = Curves.easeInOutCubic;
  static const double _searchFieldHeight = 38;

  final TextEditingController _controller = TextEditingController();
  final FocusNode _focusNode = FocusNode();

  String _search = "";
  bool _focused = false;

  bool get _searchActive => _focused || _search.trim().isNotEmpty;

  @override
  void initState() {
    super.initState();
    _focusNode.addListener(() {
      if (!mounted) return;
      setState(() {
        _focused = _focusNode.hasFocus;
      });
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    _focusNode.dispose();
    super.dispose();
  }

  List<_SearchTransaction> get _visibleTransactions {
    final query = _search.trim().toLowerCase();

    if (query.isEmpty) {
      return _defaultSearchTransactions;
    }

    final terms =
        query.split(RegExp(r"\s+")).where((term) => term.isNotEmpty).toList();

    return _allSearchTransactions
        .where((transaction) => transaction.matches(terms))
        .toList();
  }

  @override
  Widget build(BuildContext context) {
    final searchActive = _searchActive;

    return Container(
      clipBehavior: Clip.antiAlias,
      height: MediaQuery.of(context).size.height * 0.92,
      decoration: const BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.vertical(top: Radius.circular(22)),
      ),
      child: SafeArea(
        top: false,
        child: Column(
          children: [
            AnimatedContainer(
              duration: _searchTransitionDuration,
              curve: _searchTransitionCurve,
              width: double.infinity,
              color: const Color(0xffefefef),
              padding: EdgeInsets.fromLTRB(
                14,
                searchActive ? 8 : 14,
                14,
                searchActive ? 8 : 12,
              ),
              child: AnimatedSize(
                duration: _searchTransitionDuration,
                curve: _searchTransitionCurve,
                alignment: Alignment.topCenter,
                child: _startHeader(),
              ),
            ),
            Divider(height: 1, color: Colors.grey.shade300),
            Expanded(
              child: AnimatedPadding(
                duration: _searchTransitionDuration,
                curve: _searchTransitionCurve,
                padding: EdgeInsets.only(top: searchActive ? 17 : 29),
                child: _visibleTransactions.isEmpty
                    ? const Center(
                        child: Text(
                          "Keine Umsätze gefunden",
                          style: TextStyle(
                            fontSize: 18,
                            fontWeight: FontWeight.w600,
                          ),
                        ),
                      )
                    : ListView(
                        keyboardDismissBehavior:
                            ScrollViewKeyboardDismissBehavior.onDrag,
                        padding: const EdgeInsets.fromLTRB(12, 0, 12, 34),
                        children: _groupedResultWidgets(_visibleTransactions),
                      ),
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _startHeader() {
    final searchActive = _searchActive;

    return Column(
      children: [
        AnimatedContainer(
          duration: _searchTransitionDuration,
          curve: _searchTransitionCurve,
          height: searchActive ? 0 : 42,
          width: double.infinity,
          child: ClipRect(
            child: AnimatedOpacity(
              duration: _searchTransitionDuration,
              curve: _searchTransitionCurve,
              opacity: searchActive ? 0 : 1,
              child: _searchTitleBar(),
            ),
          ),
        ),
        AnimatedContainer(
          duration: _searchTransitionDuration,
          curve: _searchTransitionCurve,
          height: searchActive ? 0 : 2,
        ),
        _searchHeaderRow(),
      ],
    );
  }

  Widget _searchTitleBar() {
    return SizedBox(
      height: 42,
      width: double.infinity,
      child: Stack(
        children: [
          const Positioned(
            top: 2,
            left: 0,
            right: 0,
            child: Text(
              "Umsatzsuche",
              textAlign: TextAlign.center,
              style: TextStyle(
                fontSize: 15.8,
                fontWeight: FontWeight.w600,
                color: Colors.black,
              ),
            ),
          ),
          Positioned(
            top: -11,
            right: -4,
            child: IconButton(
              constraints: const BoxConstraints.tightFor(width: 48, height: 48),
              padding: EdgeInsets.zero,
              icon: const _ThinCloseIcon(size: 32),
              onPressed: () => Navigator.pop(context),
            ),
          ),
        ],
      ),
    );
  }

  Widget _searchHeaderRow() {
    final showCancel = _searchActive;

    return Row(
      crossAxisAlignment: CrossAxisAlignment.center,
      children: [
        Expanded(child: _searchField(showClearButton: _search.isNotEmpty)),
        AnimatedSwitcher(
          duration: _searchTransitionDuration,
          reverseDuration: _searchTransitionDuration,
          switchInCurve: _searchTransitionCurve,
          switchOutCurve: _searchTransitionCurve,
          transitionBuilder: (child, animation) {
            return SizeTransition(
              axis: Axis.horizontal,
              axisAlignment: 1,
              sizeFactor: animation,
              child: FadeTransition(opacity: animation, child: child),
            );
          },
          child: showCancel
              ? Padding(
                  key: const ValueKey("cancel-search"),
                  padding: const EdgeInsets.only(left: 10),
                  child: TextButton(
                    style: TextButton.styleFrom(
                      minimumSize: const Size(0, _searchFieldHeight),
                      padding: const EdgeInsets.symmetric(horizontal: 0),
                      tapTargetSize: MaterialTapTargetSize.shrinkWrap,
                    ),
                    onPressed: () {
                      _controller.clear();
                      _focusNode.unfocus();
                      setState(() {
                        _search = "";
                        _focused = false;
                      });
                    },
                    child: const Text(
                      "Abbrechen",
                      style: TextStyle(
                        color: Colors.black,
                        fontSize: 14.4,
                        fontWeight: FontWeight.w500,
                      ),
                    ),
                  ),
                )
              : const SizedBox(
                  key: ValueKey("no-cancel-search"),
                  height: _searchFieldHeight,
                  width: 0,
                ),
        ),
      ],
    );
  }

  Widget _searchField({bool showClearButton = false}) {
    return GestureDetector(
      behavior: HitTestBehavior.opaque,
      onTap: () => _focusNode.requestFocus(),
      child: Container(
        height: _searchFieldHeight,
        decoration: BoxDecoration(
          color: const Color(0xffdddddd),
          borderRadius: BorderRadius.circular(13),
        ),
        child: Center(
          child: TextField(
            controller: _controller,
            focusNode: _focusNode,
            onTap: () => _focusNode.requestFocus(),
            onChanged: (value) {
              setState(() {
                _search = value;
              });
            },
            style: const TextStyle(fontSize: 18, fontWeight: FontWeight.w500),
            textAlignVertical: TextAlignVertical.center,
            decoration: InputDecoration(
              isDense: true,
              hintText: "Suchen",
              hintStyle: TextStyle(
                color: Colors.grey.shade500,
                fontSize: 18,
                fontWeight: FontWeight.w400,
              ),
              prefixIcon: Padding(
                padding: const EdgeInsets.only(left: 6),
                child: Icon(
                  Icons.search,
                  size: 25,
                  color: Colors.grey.shade500,
                  weight: 300,
                ),
              ),
              prefixIconConstraints: const BoxConstraints(
                minWidth: 31,
                minHeight: _searchFieldHeight,
              ),
              suffixIcon: showClearButton
                  ? IconButton(
                      padding: const EdgeInsets.only(left: 6),
                      constraints: const BoxConstraints(
                        minWidth: 34,
                        minHeight: _searchFieldHeight,
                      ),
                      icon: Icon(Icons.cancel, color: Colors.grey.shade600),
                      onPressed: () {
                        _controller.clear();
                        _focusNode.requestFocus();
                        setState(() {
                          _search = "";
                        });
                      },
                    )
                  : null,
              border: InputBorder.none,
              contentPadding: const EdgeInsets.only(
                top: 8,
                bottom: 7,
                right: 12,
              ),
            ),
          ),
        ),
      ),
    );
  }

  List<Widget> _groupedResultWidgets(List<_SearchTransaction> items) {
    final widgets = <Widget>[];
    var index = 0;

    while (index < items.length) {
      final first = items[index];
      final groupItems = <_SearchTransaction>[];

      while (index < items.length && items[index].groupKey == first.groupKey) {
        groupItems.add(items[index]);
        index++;
      }

      widgets.add(
        _SearchGroupHeader(title: first.groupTitle, date: first.groupDate),
      );
      widgets.add(_SearchResultCard(items: groupItems));
      widgets.add(const SizedBox(height: 27));
    }

    return widgets;
  }
}

class _SearchGroupHeader extends StatelessWidget {
  final String title;
  final String? date;

  const _SearchGroupHeader({required this.title, this.date});

  @override
  Widget build(BuildContext context) {
    final isRelativeDay = title == "Heute" || title == "Gestern";
    final hasDate = date != null;

    return Padding(
      padding: EdgeInsets.only(left: isRelativeDay ? 2 : 0, bottom: 11),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            title,
            style: TextStyle(
              fontSize: hasDate ? 18.6 : (isRelativeDay ? 14.9 : 12.4),
              fontWeight: FontWeight.w600,
              color: hasDate ? Colors.black87 : const Color(0xff4a4a4a),
            ),
          ),
          if (hasDate) ...[
            const SizedBox(height: 3),
            Text(
              date!,
              style: const TextStyle(
                fontSize: 12.4,
                fontWeight: FontWeight.w600,
                color: Color(0xff4a4a4a),
              ),
            ),
          ],
        ],
      ),
    );
  }
}

class _ThinCloseIcon extends StatelessWidget {
  final double size;

  const _ThinCloseIcon({required this.size});

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: size,
      height: size,
      child: CustomPaint(painter: _ThinCloseIconPainter()),
    );
  }
}

class _ThinCloseIconPainter extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.black
      ..strokeWidth = 1.9
      ..strokeCap = StrokeCap.round
      ..style = PaintingStyle.stroke;

    canvas.drawLine(
      Offset(size.width * 0.28, size.height * 0.28),
      Offset(size.width * 0.72, size.height * 0.72),
      paint,
    );
    canvas.drawLine(
      Offset(size.width * 0.72, size.height * 0.28),
      Offset(size.width * 0.28, size.height * 0.72),
      paint,
    );
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}

class _SearchResultCard extends StatelessWidget {
  final List<_SearchTransaction> items;

  const _SearchResultCard({required this.items});

  @override
  Widget build(BuildContext context) {
    return Container(
      clipBehavior: Clip.antiAlias,
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(13),
        border: Border.all(color: const Color(0xffdddddd)),
        boxShadow: [
          BoxShadow(
            color: Colors.black.withValues(alpha: 0.065),
            blurRadius: 16,
            spreadRadius: 0.8,
            offset: const Offset(0, 5),
          ),
        ],
      ),
      child: Column(
        children: [
          for (var i = 0; i < items.length; i++) ...[
            _SearchResultTile(transaction: items[i]),
            if (i != items.length - 1)
              Divider(
                height: 1,
                thickness: 1,
                color: Colors.grey.shade300,
                indent: 12,
                endIndent: 12,
              ),
          ],
        ],
      ),
    );
  }
}

class _SearchResultTile extends StatelessWidget {
  final _SearchTransaction transaction;

  const _SearchResultTile({required this.transaction});

  @override
  Widget build(BuildContext context) {
    final isOnesty = transaction.title == "ONESTY Finance GmbH";
    final usesTallPositiveFrame = _usesTallPositiveFrame(transaction.title);
    final titleFontSize = isOnesty ? 12.6 : 14.2;
    final subtitleFontSize = 13.0;
    final amountFontSize = isOnesty ? 12.8 : 16.0;
    final positiveHorizontalPadding =
        usesTallPositiveFrame ? (isOnesty ? 7.95 : 10.6) : 8.0;
    final positiveVerticalPadding =
        usesTallPositiveFrame ? (isOnesty ? 3.15 : 3.85) : 2.6;
    final positiveMinHeight =
        usesTallPositiveFrame ? (isOnesty ? 21.0 : 28.5) : null;

    return Padding(
      padding: const EdgeInsets.fromLTRB(14, 16, 16, 16),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Transform.translate(
            offset: const Offset(-4, 0),
            child: SizedBox(
              width: 37,
              height: 37,
              child: transaction.emptyCircle
                  ? const _DashedCircleIcon(size: 37)
                  : _transactionAssetIcon(transaction.iconAssetPath!, size: 37),
            ),
          ),
          const SizedBox(width: 10),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  transaction.title,
                  maxLines: 3,
                  overflow: TextOverflow.ellipsis,
                  style: TextStyle(
                    fontSize: titleFontSize,
                    fontWeight: FontWeight.w600,
                    height: 1.12,
                  ),
                ),
                const SizedBox(height: 4),
                Text(
                  transaction.subtitle,
                  style: TextStyle(
                    fontSize: subtitleFontSize,
                    fontWeight: FontWeight.w600,
                    color: Colors.grey.shade700,
                    height: 1.1,
                  ),
                ),
                if (transaction.detail.isNotEmpty)
                  Text(
                    transaction.detail,
                    style: TextStyle(
                      fontSize: subtitleFontSize,
                      fontWeight: FontWeight.w600,
                      color: Colors.grey.shade700,
                    ),
                  ),
                const SizedBox(height: 14),
                Align(
                  alignment: Alignment.centerRight,
                  child: transaction.positive
                      ? Transform.translate(
                          offset: const Offset(6, 0),
                          child: Container(
                            constraints: positiveMinHeight == null
                                ? null
                                : BoxConstraints(minHeight: positiveMinHeight),
                            padding: EdgeInsets.symmetric(
                              horizontal: positiveHorizontalPadding,
                              vertical: positiveVerticalPadding,
                            ),
                            decoration: BoxDecoration(
                              color: _positiveAmountFrameColor,
                              borderRadius: BorderRadius.circular(30),
                            ),
                            child: Center(
                              widthFactor: 1,
                              heightFactor: 1,
                              child: Text(
                                transaction.amount,
                                textAlign: TextAlign.center,
                                style: TextStyle(
                                  fontSize: amountFontSize,
                                  fontWeight: FontWeight.w500,
                                  height: 1.0,
                                  color: const Color(0xff2f6f00),
                                ),
                              ),
                            ),
                          ),
                        )
                      : Text(
                          transaction.amount,
                          style: TextStyle(
                            fontSize: amountFontSize,
                            fontWeight: FontWeight.w500,
                            height: 1.0,
                            color: Colors.black87,
                          ),
                        ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class _DashedCircleIcon extends StatelessWidget {
  final double size;

  const _DashedCircleIcon({required this.size});

  @override
  Widget build(BuildContext context) {
    return CustomPaint(
      painter: _DashedCirclePainter(),
      size: Size(size, size),
    );
  }
}

class _DashedCirclePainter extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.grey.shade400
      ..style = PaintingStyle.stroke
      ..strokeWidth = 1.8;

    final rect = Rect.fromCircle(
      center: Offset(size.width / 2, size.height / 2),
      radius: size.width / 2 - 3,
    );

    const dashCount = 18;
    for (var i = 0; i < dashCount; i++) {
      final start = i * 2 * math.pi / dashCount;
      canvas.drawArc(rect, start, math.pi / dashCount, false, paint);
    }
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}

class _BankRefreshSpinner extends StatefulWidget {
  final double progress;
  final bool spinning;

  const _BankRefreshSpinner({required this.progress, required this.spinning});

  @override
  State<_BankRefreshSpinner> createState() => _BankRefreshSpinnerState();
}

class _BankRefreshSpinnerState extends State<_BankRefreshSpinner>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;

  @override
  void initState() {
    super.initState();

    _controller = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 4250),
    );

    if (widget.spinning) {
      _controller.repeat();
    }
  }

  @override
  void didUpdateWidget(covariant _BankRefreshSpinner oldWidget) {
    super.didUpdateWidget(oldWidget);

    if (widget.spinning && !_controller.isAnimating) {
      _controller.repeat();
    }

    if (!widget.spinning && _controller.isAnimating) {
      _controller.stop();
      _controller.value = 0;
    }
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: 29,
      height: 29,
      child: AnimatedBuilder(
        animation: _controller,
        builder: (context, child) {
          return CustomPaint(
            painter: _BankRefreshSpinnerPainter(
              progress: widget.spinning ? 1.0 : widget.progress,
              rotation: widget.spinning ? _controller.value : 0.0,
              spinning: widget.spinning,
            ),
          );
        },
      ),
    );
  }
}

class _BankRefreshSpinnerPainter extends CustomPainter {
  final double progress;
  final double rotation;
  final bool spinning;

  const _BankRefreshSpinnerPainter({
    required this.progress,
    required this.rotation,
    required this.spinning,
  });

  @override
  void paint(Canvas canvas, Size size) {
    const spokeCount = 8;
    final visibleSpokes = spinning
        ? spokeCount
        : (spokeCount * progress).ceil().clamp(0, spokeCount);

    if (visibleSpokes == 0) return;

    final center = Offset(size.width / 2, size.height / 2);
    final radius = size.width * 0.32;

    canvas.save();
    canvas.translate(center.dx, center.dy);
    canvas.rotate(rotation * 2 * math.pi);

    for (var i = 0; i < visibleSpokes; i++) {
      final opacityBase =
          spinning ? (i + 1) / spokeCount : (i + 1) / visibleSpokes;

      final paint = Paint()
        ..color = const Color(
          0xff5f5f5f,
        ).withValues(alpha: 0.18 + opacityBase * 0.72)
        ..strokeWidth = 4.2
        ..strokeCap = StrokeCap.round;

      canvas.drawLine(Offset(0, -radius), Offset(0, -radius - 8), paint);

      canvas.rotate(2 * math.pi / spokeCount);
    }

    canvas.restore();
  }

  @override
  bool shouldRepaint(covariant _BankRefreshSpinnerPainter oldDelegate) {
    return oldDelegate.progress != progress ||
        oldDelegate.rotation != rotation ||
        oldDelegate.spinning != spinning;
  }
}
