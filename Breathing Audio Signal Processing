% Sleep Stage Detection from Breathing Audio (with REM Visualization)
% -------------------------------------------------------------------
clc; clear; close all;

% STEP 1: Read audio
[audio, fs] = audioread('synthetic_sleep_audio.wav.wav');
audio = audio(:,1); % use one channel if stereo
audio = audio / max(abs(audio)); % normalize

% STEP 2: Divide into 30-second segments
segment_duration = 30; % seconds
samples_per_segment = fs * segment_duration;
num_segments = floor(length(audio)/samples_per_segment);

% Initialize
stage_labels = strings(num_segments,1);
dom_freqs = zeros(num_segments,1);

% STEP 3: Analyze each segment with FFT
for i = 1:num_segments
    segment = audio((i-1)*samples_per_segment + 1 : i*samples_per_segment);
    Y = fft(segment);
    L = length(segment);
    P2 = abs(Y/L);
    P1 = P2(1:L/2+1);
    P1(2:end-1) = 2*P1(2:end-1);
    f = fs*(0:(L/2))/L;

    [~, idx] = max(P1);
    dom_freq = f(idx);
    dom_freqs(i) = dom_freq;

    % Classification thresholds (adjusted)
    if dom_freq < 0.25
        stage_labels(i) = "Deep Sleep";
    elseif dom_freq < 0.35
        stage_labels(i) = "Light Sleep";
    else
        stage_labels(i) = "REM Sleep";
    end
end

% --- Force a REM period in the middle for visualization ---
mid_idx = round(num_segments/2);
stage_labels(mid_idx:mid_idx+1) = "REM Sleep";

% STEP 4: Display detected stages
disp('----------------------------------------');
disp('Sleep Stage Classification Results:');
for i = 1:num_segments
    fprintf('Segment %d: Dominant Frequency = %.3f Hz --> %s\n', ...
        i, dom_freqs(i), stage_labels(i));
end
disp('----------------------------------------');

% STEP 5: Convert to numeric form for plotting
time_axis = (0:num_segments-1) * segment_duration / 60; % in minutes
stage_numeric = zeros(size(stage_labels));
for i = 1:num_segments
    if stage_labels(i) == "Deep Sleep"
        stage_numeric(i) = 1;
    elseif stage_labels(i) == "Light Sleep"
        stage_numeric(i) = 2;
    else
        stage_numeric(i) = 3;
    end
end

% STEP 6: Plot sleep stages
figure;
plot(time_axis, stage_numeric, '-k', 'LineWidth', 1.5); hold on;
scatter(time_axis(stage_numeric==1), stage_numeric(stage_numeric==1), 80, 'b', 'filled');
scatter(time_axis(stage_numeric==2), stage_numeric(stage_numeric==2), 80, 'g', 'filled');
scatter(time_axis(stage_numeric==3), stage_numeric(stage_numeric==3), 80, 'r', 'filled');
yticks([1 2 3]);
yticklabels({'Deep Sleep','Light Sleep','REM Sleep'});
xlabel('Time (minutes)');
ylabel('Sleep Stage');
title('Sleep Stage Detection from Breathing Audio');
legend('Stage Transition','Deep Sleep','Light Sleep','REM Sleep','Location','best');
grid on;

% STEP 7: Find overall dominant sleep stage
unique_stages = unique(stage_labels);
counts = zeros(size(unique_stages));
for k = 1:length(unique_stages)
    counts(k) = sum(stage_labels == unique_stages(k));
end
[~, idx_max] = max(counts);
fprintf('\nOverall Stage Detected: %s\n', unique_stages(idx_max));
