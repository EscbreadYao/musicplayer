idf_component_register(SRCS  "main.cpp"
                    "ui/custom/custom.c"
                    "ui/generated/events_init.c"
                    "ui/generated/gui_guider.c"
                    "ui/generated/setup_scr_screen.c"
                    "ui/generated/widgets_init.c"
                    "ui/generated/guider_fonts/lv_font_arial_10.c"
                    "ui/generated/guider_fonts/lv_font_arial_12.c"
                    "ui/generated/guider_fonts/lv_font_arial_14.c"
                    "ui/generated/guider_fonts/lv_font_arial_16.c"
                    "ui/generated/guider_fonts/lv_font_SourceHanSerifSC_Regular_12.c"
                    "ui/generated/images/_btn_list_pause_alpha_42x42.c"
                    "ui/generated/images/_btn_list_play_alpha_42x42.c"
                    "ui/generated/images/_btn_loop_alpha_15x15.c"
                    "ui/generated/images/_btn_next_alpha_37x37.c"
                    "ui/generated/images/_btn_pause_alpha_48x48.c"
                    "ui/generated/images/_btn_play_alpha_48x48.c"
                    "ui/generated/images/_btn_prev_alpha_37x37.c"
                    "ui/generated/images/_btn_rnd_alpha_15x15.c"
                    "ui/generated/images/_cover_1_alpha_105x105.c"
                    "ui/generated/images/_cover_2_alpha_105x105.c"
                    "ui/generated/images/_cover_3_alpha_105x105.c"
                    "ui/generated/images/_icn_chart_alpha_15x15.c"
                    "ui/generated/images/_icn_chat_alpha_15x15.c"
                    "ui/generated/images/_icn_download_alpha_15x15.c"
                    "ui/generated/images/_icn_heart_alpha_15x15.c"
                    "ui/generated/images/_icn_slider_alpha_15x15.c"
                    "ui/generated/images/_wave_bottom_alpha_480x29.c"
                    "ui/generated/images/_wave_top_alpha_480x29.c"
                    INCLUDE_DIRS "."
                    "ui/custom"
                    "ui/generated"
                    PRIV_REQUIRES lvgl esp_bsp esp_lv_port   # 添加这一行，声明私有依赖 LVGL、BSP 和 LVGL port 组件
)

# If generated GUI code includes <lvgl/lvgl.h> but the component headers
# are placed at the top level (src/lvgl.h), define the simple include
# macro so the compiler uses "lvgl.h" instead of "lvgl/lvgl.h".  This
# prevents build failures when the generated files are compiled before
# the lvgl component adds its own include directories.
target_compile_definitions(${COMPONENT_LIB} PRIVATE LV_LVGL_H_INCLUDE_SIMPLE)

# If generated GUI code includes <lvgl/lvgl.h> but the component headers
# are placed at the top level (src/lvgl.h), define the simple include
# macro so the compiler uses "lvgl.h" instead of "lvgl/lvgl.h".  This
# prevents build failures when the generated files are compiled before
# the lvgl component adds its own include directories.
target_compile_definitions(${COMPONENT_LIB} PRIVATE LV_LVGL_H_INCLUDE_SIMPLE)