Card Widget
/// <<< This is the card >>> ///

import 'package:flutter/material.dart';
import 'package:flutter_screenutil/flutter_screenutil.dart';
import 'package:get/get.dart';
import 'custom_slider_controller.dart';

class CustomSliderCard extends StatelessWidget {
  final CustomSliderController controller;
  final String? label;

  const CustomSliderCard({
    super.key,
    required this.controller,
    this.label,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(vertical: 16),
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(16),
      ),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          if (label != null) ...[
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text(
                  label!,
                  style: const TextStyle(
                    fontSize: 14,
                    fontWeight: FontWeight.w600,
                    color: Color(0xFF1D4A52),
                  ),
                ),
                Obx(
                  () => Text(
                    controller.value.value.toInt().toString(),
                    style: const TextStyle(
                      fontSize: 13,
                      fontWeight: FontWeight.bold,
                      color: Color(0xFF1D4A52),
                    ),
                  ),
                ),
              ],
            ),
            const SizedBox(height: 12),
          ],
          _SliderTrack(controller: controller),
        ],
      ),
    );
  }
}

class _SliderTrack extends StatelessWidget {
  final CustomSliderController controller;

  const _SliderTrack({required this.controller});

  static const int _steps = 5;
  static const int _count = 5;

  void _updateFromOffset(BuildContext context, double dx) {
    final box = context.findRenderObject() as RenderBox?;
    if (box == null) return;

    final ratio = (dx / box.size.width).clamp(0.0, 1.0);
    final snapped = (ratio * _steps).round();

    controller.setValue(controller.min + snapped.toDouble());
  }

  @override
  Widget build(BuildContext context) {
    return Obx(() {
      final progress = controller.normalized;

      return GestureDetector(
        onHorizontalDragUpdate: (d) =>
            _updateFromOffset(context, d.localPosition.dx),
        onTapDown: (d) =>
            _updateFromOffset(context, d.localPosition.dx),
        child: Column(
          children: [
            SizedBox(
              height: 20.h,
              child: Stack(
                alignment: Alignment.centerLeft,
                children: [
                  ClipRRect(
                    borderRadius: BorderRadius.circular(7.r),
                    child: Row(
                      children: [
                        Flexible(
                          flex: (progress * 1000).round().clamp(1, 999),
                          child: Container(
                            height: 14.h,
                            color: const Color(0xFF1D4A52),
                          ),
                        ),
                        Flexible(
                          flex: ((1 - progress) * 1000)
                              .round()
                              .clamp(1, 999),
                          child: Container(
                            height: 14.h,
                            color: const Color(0xFFE8E0C8),
                          ),
                        ),
                      ],
                    ),
                  ),

                  /// Thumb
                  FractionallySizedBox(
                    widthFactor: progress,
                    child: Align(
                      alignment: Alignment.centerRight,
                      child: Container(
                        width: 20.w,
                        height: 20.h,
                        decoration: BoxDecoration(
                          color: Colors.white,
                          shape: BoxShape.circle,
                          border: Border.all(
                            color: const Color(0xFF1D4A52),
                            width: 1.5.w,
                          ),
                          boxShadow: [
                            BoxShadow(
                              color: Colors.black.withOpacity(0.15),
                              blurRadius: 4.r,
                            ),
                          ],
                        ),
                      ),
                    ),
                  ),
                ],
              ),
            ),

            SizedBox(height: 6.h),

            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: List.generate(_count, (i) {
                final labelVal = (controller.min + i).toInt();

                final isActive =
                    controller.value.value.toInt() >= labelVal;

                return Text(
                  '$labelVal',
                  style: TextStyle(
                    fontSize: 12.sp,
                    fontWeight: FontWeight.w600,
                    color: isActive
                        ? const Color(0xFF1D4A52)
                        : const Color(0xFFD4C9A8),
                  ),
                );
              }),
            ),
          ],
        ),
      );
    });
  }
}
Controller
/// <<< This is the controller >>> ///

import 'package:get/get.dart';

class CustomSliderController {
  final RxDouble value;
  final double min;
  final double max;

  CustomSliderController({
    double initialValue = 0.0,
    this.min = 0.0,
    this.max = 1.0,
  }) : value = initialValue.obs;

  void setValue(double newValue) =>
      value.value = newValue.clamp(min, max);

  void reset() => value.value = min;

  double get normalized => (value.value - min) / (max - min);

  void dispose() => value.close();
}
How to Use It

Declare the controllers inside your view page controller.

final establishing =
    CustomSliderController(initialValue: 2, min: 1, max: 5);

final creating =
    CustomSliderController(initialValue: 2, min: 1, max: 5);

final managingClassroom =
    CustomSliderController(initialValue: 2, min: 1, max: 5);

final managingStudent =
    CustomSliderController(initialValue: 2, min: 1, max: 5);
Your View
CustomSliderCard(
  controller: controller.managingStudent,
)

You just need to declare the controller and pass it to the slider card.
