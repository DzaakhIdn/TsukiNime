lib/
  main.dart
  app.dart

  core/
    constants/
      app_constants.dart
    theme/
      app_theme.dart
      colors.dart
      text_styles.dart
    router/
      app_router.dart
      routes.dart
    network/
      dio_provider.dart
      api_client.dart
      network_exceptions.dart
    utils/
      date_utils.dart
      result.dart
    widgets/
      empty_state.dart
      error_view.dart
      loading_view.dart
      rating_stars.dart

  features/
    anime_catalog/                 # data dari Jikan/AniList (search, detail, seasonal)
      data/
        datasources/
          jikan_remote_datasource.dart
          anilist_remote_datasource.dart
        models/
          anime_dto.dart            # mapping JSON/GraphQL -> model
        repositories/
          anime_repository_impl.dart
      domain/
        entities/
          anime.dart                # entitas bersih untuk UI
        repositories/
          anime_repository.dart     # interface
        usecases/
          search_anime.dart
          get_anime_detail.dart
          get_seasonal_anime.dart
      presentation/
        providers/
          anime_search_provider.dart
          anime_detail_provider.dart
          seasonal_provider.dart
        pages/
          search_page.dart
          anime_detail_page.dart
          seasonal_page.dart
        widgets/
          anime_card.dart
          anime_grid.dart
          genre_chips.dart

    library/                       # list personal kamu (watching/completed/dropped/etc)
      data/
        datasources/
          library_local_datasource.dart   # Hive boxes
        models/
          library_entry_model.dart        # adapter Hive
          watch_log_model.dart            # log episode/tanggal
        repositories/
          library_repository_impl.dart
      domain/
        entities/
          library_entry.dart
          watch_log.dart
        repositories/
          library_repository.dart
        usecases/
          add_to_library.dart
          update_status.dart
          update_progress.dart
          rate_anime.dart
          log_watch_activity.dart
          get_library.dart
      presentation/
        providers/
          library_provider.dart
          library_filters_provider.dart
        pages/
          library_page.dart               # tab utama list kamu
          edit_entry_page.dart            # ubah status/progress/rating
          status_list_page.dart           # list per status (Watching, Completed, dst)
        widgets/
          status_tabs.dart
          progress_button.dart
          library_anime_tile.dart

    stats/                         # statistik dari data personal (lokal)
      domain/
        entities/
          weekly_progress.dart
        usecases/
          get_weekly_progress.dart
          get_overview_stats.dart
      presentation/
        providers/
          stats_provider.dart
        pages/
          stats_page.dart
        widgets/
          weekly_bar.dart
          overview_cards.dart

    settings/
      data/
        datasources/
          settings_local_datasource.dart
      domain/
        entities/
          settings.dart
      presentation/
        pages/
          settings_page.dart
          about_page.dart
          backup_restore_page.dart
        widgets/
          setting_tile.dart
